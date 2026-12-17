<script setup lang="ts">
import { computed, onMounted, ref } from "vue";

import {
  approveIssueWrite,
  approveCodeChange,
  approveKnowledgeNote,
  batchAgentTasks,
  getHealth,
  getAgentTask,
  getAuthToken,
  getIndexStatus,
  indexSource,
  login,
  listAgentTasks,
  listProjects,
  previewCodeChange,
  previewIssueWrite,
  previewKnowledgeNote,
  resumeAgentTask,
  submitAnswerFeedback,
  isAgentStreamCancelled,
  streamAgent,
  setAuthToken,
  type AgentResponse,
  type AgentProgressEvent,
  type AgentTaskSummary,
  type AgentTaskBatchAction,
  type CodeChangePreview,
  type HealthResponse,
  type IndexResponse,
  type IndexStatusResponse,
  type IssueWritePreview,
  type KnowledgeNotePreview,
  type Project,
  type SearchHit,
} from "./api/client";
import { renderMarkdown, type MarkdownBlock } from "./markdown";

const query = ref("");
const results = ref<SearchHit[]>([]);
const answer = ref<AgentResponse | null>(null);
const indexInfo = ref<IndexResponse | IndexStatusResponse | null>(null);
const projects = ref<Project[]>([]);
const selectedProjectId = ref("sample-data");
const selectedActorId = ref("local-demo");
const status = ref("等待连接后端");
const backendHealth = ref<"checking" | "online" | "offline">("checking");
const healthDetails = ref<HealthResponse | null>(null);
const isLoading = ref(false);
const isIndexing = ref(false);
const requestError = ref("");
const retryAction = ref<"bootstrap" | "search" | "index" | null>(null);
const noteTitle = ref("DevSage knowledge note");
const noteContent = ref("");
const noteTargetPath = ref("DevMind/answer.md");
const pendingPreview = ref<KnowledgeNotePreview | null>(null);
const writebackStatus = ref("");
const codeTargetPath = ref("repositories/springboot-demo/README.md");
const codeContent = ref("");
const pendingCodePreview = ref<CodeChangePreview | null>(null);
const codeWritebackStatus = ref("");
const issueTitle = ref("");
const issueBody = ref("");
const issueLabels = ref("bug, troubleshooting");
const pendingIssuePreview = ref<IssueWritePreview | null>(null);
const issueWriteStatus = ref("");
const authToken = ref(getAuthToken());
const loginUsername = ref("");
const loginPassword = ref("");
const loginStatus = ref("");
const isLoggingIn = ref(false);
const authUsername = ref("");
const feedbackRating = ref<"helpful" | "needs_revision" | null>(null);
const feedbackComment = ref("");
const feedbackIncorrectCitations = ref<string[]>([]);
const feedbackCorrectionText = ref("");
const feedbackStatus = ref("");
const isSubmittingFeedback = ref(false);
const showExecutionDetails = ref(false);
const copiedKey = ref("");
let copyResetTimer: ReturnType<typeof setTimeout> | null = null;
const agentPhase = ref("");
const agentProgressSteps = ref<AgentProgressEvent[]>([]);
const taskRecords = ref<AgentTaskSummary[]>([]);
const selectedTask = ref<AgentResponse | null>(null);
const isLoadingTasks = ref(false);
const taskLoadError = ref("");
const taskActionId = ref("");
const taskStatusFilter = ref("all");
const taskSortBy = ref<"updated_at" | "runtime_ms">("updated_at");
const taskSortOrder = ref<"asc" | "desc">("desc");
const selectedTaskIds = ref<string[]>([]);
const isBatchingTasks = ref(false);
const taskBatchStatus = ref("");
const taskStatusOptions = [
  { value: "all", label: "全部状态" },
  { value: "completed", label: "已完成" },
  { value: "insufficient_evidence", label: "证据不足" },
  { value: "failed", label: "失败" },
  { value: "cancelled", label: "已取消" },
  { value: "tool_limit_reached", label: "工具上限" },
  { value: "step_limit_reached", label: "步骤上限" },
  { value: "task_timeout", label: "任务超时" },
];
const selectedResumableTaskIds = computed(() =>
  taskRecords.value
    .filter((task) => selectedTaskIds.value.includes(task.task_id) && task.resumable)
    .map((task) => task.task_id),
);
const allVisibleTasksSelected = computed(() =>
  taskRecords.value.length > 0 && taskRecords.value.every((task) => selectedTaskIds.value.includes(task.task_id)),
);
type WorkspaceViewId = "workspace" | "knowledge" | "retrieval" | "tasks" | "evaluation" | "settings";
const activeView = ref<WorkspaceViewId>("workspace");
let agentAbortController: AbortController | null = null;

const workspaceViews: Array<{ id: WorkspaceViewId; label: string; icon: string; description: string }> = [
  { id: "workspace", label: "工作台", icon: "⌂", description: "问题、答案与证据" },
  { id: "knowledge", label: "知识库", icon: "▤", description: "项目、文件与索引" },
  { id: "retrieval", label: "检索实验室", icon: "⌕", description: "排序与 Chunk 检查" },
  { id: "tasks", label: "任务记录", icon: "◷", description: "运行、恢复与重试" },
  { id: "evaluation", label: "评测中心", icon: "◒", description: "质量、延迟与失败案例" },
  { id: "settings", label: "设置", icon: "⚙", description: "认证、成员与审计边界" },
];

interface ExampleQuery {
  label: string;
  query: string;
  projectId?: string;
}

interface ExampleGroup {
  label: string;
  icon: string;
  tone: string;
  examples: ExampleQuery[];
}

const exampleGroups: ExampleGroup[] = [
  {
    label: "故障排查",
    icon: "!",
    tone: "troubleshooting",
    examples: [{ label: "8080 端口占用怎么排查？", query: "8080 端口被占用，应该怎么排查？", projectId: "sample-data" }],
  },
  {
    label: "代码定位",
    icon: "</>",
    tone: "code",
    examples: [
      { label: "Spring Boot 用户接口在哪？", query: "示例 Spring Boot 项目的用户接口入口在哪个类？", projectId: "sample-data" },
      { label: "用户查询涉及哪些文件？", query: "示例 Spring Boot 项目包含哪些与用户查询相关的文件？", projectId: "sample-data" },
    ],
  },
  {
    label: "认证与权限",
    icon: "✓",
    tone: "auth",
    examples: [
      { label: "Laravel 任务接口为什么 401？", query: "Laravel 登录成功后访问任务列表为什么返回 401？", projectId: "sample-data" },
      { label: "本地 actor 和正式认证有什么区别？", query: "项目的本地 actor 权限和正式身份认证有什么区别？", projectId: "sample-data" },
    ],
  },
  {
    label: "Vault 知识库",
    icon: "⌂",
    tone: "vault",
    examples: [
      {
        label: "Vault 的目录分别负责什么？",
        query: "Obsidian 知识库的核心目录分别负责什么？",
        projectId: "obsidian-vault",
      },
      {
        label: "如何从 Inbox 进入 Research？",
        query: "Obsidian 知识库的研究资料应该如何从 Inbox 进入 Research？",
        projectId: "obsidian-vault",
      },
      {
        label: "哪些 Obsidian 插件值得先装？",
        query: "第一次使用 Obsidian，哪些插件最值得先安装？",
        projectId: "obsidian-vault",
      },
      {
        label: "如何记录一次 Agent 评估？",
        query: "如何使用 Agent Evaluation Template 记录一次完整评估？",
        projectId: "obsidian-vault",
      },
      {
        label: "如何搭建个人 AI 工作流？",
        query: "如何把 ChatGPT、Codex 和 Obsidian 组成个人 AI 工作流？",
        projectId: "obsidian-vault",
      },
      {
        label: "知识库如何刷新和审计？",
        query: "Obsidian 知识库每周如何刷新 Topic Index 和审计报告？",
        projectId: "obsidian-vault",
      },
    ],
  },
];

const requiresLogin = computed(() => Boolean(healthDetails.value?.auth_enabled && !authToken.value));

const currentProject = computed(() =>
  projects.value.find((project) => project.project_id === selectedProjectId.value),
);
const currentMember = computed(() =>
  currentProject.value?.members.find((member) => member.actor_id === selectedActorId.value),
);
const activeViewMeta = computed(() => workspaceViews.find((view) => view.id === activeView.value) ?? workspaceViews[0]);

const canIssueWrite = computed(() => can("issue_write_preview") || can("issue_write_approve"));
const canCodeWrite = computed(() => can("code_write_preview") || can("code_write_approve"));

const projectMismatch = computed(() => {
  const suggestedProjectId = inferProjectId(query.value);
  if (!suggestedProjectId || !currentProject.value || suggestedProjectId === currentProject.value.project_id) {
    return null;
  }
  const suggestedProject = projects.value.find((project) => project.project_id === suggestedProjectId);
  if (!suggestedProject) return null;
  return { suggestedProjectId, suggestedProject };
});

const answerBlocks = computed<MarkdownBlock[]>(() =>
  answer.value ? renderMarkdown(answer.value.answer) : [],
);

const selectedTaskBlocks = computed<MarkdownBlock[]>(() =>
  selectedTask.value ? renderMarkdown(selectedTask.value.answer) : [],
);

const keySteps = computed<string[]>(() => {
  if (!answer.value) return [];
  if (answer.value.key_steps.length) return answer.value.key_steps;
  return answer.value.report?.next_steps ?? [];
});

const indexSummary = computed(() => {
  const info = indexInfo.value;
  if (!info) return "";
  if ("indexed" in info && !info.indexed) return "索引：尚未建立";
  return `${info.document_count} files / ${info.chunk_count} chunks`;
});

function uniqueEvidence(hits: SearchHit[], limit = Number.MAX_SAFE_INTEGER): SearchHit[] {
  const seenSources = new Set<string>();
  return hits.filter((hit) => {
    if (seenSources.has(hit.source_path) || seenSources.size >= limit) return false;
    seenSources.add(hit.source_path);
    return true;
  });
}

function evidenceForResponse(response: AgentResponse): SearchHit[] {
  if (response.category !== "project_summary" || !response.citations.length) {
    return response.evidence;
  }
  const cited = response.evidence.filter((hit) => response.citations.includes(hit.citation));
  return cited.length ? cited : response.evidence;
}

const evidenceView = computed(() =>
  uniqueEvidence(results.value).map((result) => ({
    ...result,
    kind: sourceKind(result.source_path),
    blocks: renderMarkdown(result.content),
  })),
);

function can(action: string): boolean {
  return currentMember.value?.actions.includes(action) ?? false;
}

function canIndex(): boolean {
  return can("manage_project") || can("index");
}

function categoryLabel(category: string): string {
  const labels: Record<string, string> = {
    troubleshooting: "故障排查",
    code_location: "代码定位",
    knowledge: "知识问答",
    knowledge_qa: "知识问答",
    knowledge_write: "知识写回",
    project_summary: "项目总结",
    git_history: "Git 历史",
    git_diff: "Git 变更分析",
    issue_search: "Issue 检索",
    unknown: "待分类",
  };
  return labels[category] ?? category;
}

function generationLabel(mode: string, model: string | null = null): string {
  if (mode === "ai") return `AI 生成 · ${model ?? "远程模型"}`;
  if (mode === "offline_fallback") return `AI 不可用 · 已回退离线答案`;
  if (mode === "guarded") return "证据不足 · 已拦截生成";
  return "离线证据答案";
}

function sourceKind(sourcePath: string): string {
  if (sourcePath.startsWith("issues/") || sourcePath.startsWith("external-issues/")) return "Issue";
  if (sourcePath.startsWith("git/")) return "Git history";
  if (sourcePath.includes("/repositories/") || sourcePath.startsWith("repositories/")) return "Code";
  return "Document";
}

function inferProjectId(value: string): string | null {
  const normalized = value.trim().toLowerCase();
  if (!normalized) return null;
  if (/(spring\s*boot|laravel|8080|sanctum|任务接口|端口占用|本地 actor)/i.test(normalized)) {
    return "sample-data";
  }
  if (/(obsidian|vault|inbox|research|topic index|agent evaluation|个人 ai 工作流)/i.test(normalized)) {
    return "obsidian-vault";
  }
  return null;
}

function readableError(error: unknown): string {
  if (error instanceof Error && error.message.trim()) return error.message;
  return "请求没有完成，请确认后端服务仍在运行。";
}

function clearRequestError(): void {
  requestError.value = "";
  retryAction.value = null;
}

function resetFeedback(): void {
  feedbackRating.value = null;
  feedbackComment.value = "";
  feedbackIncorrectCitations.value = [];
  feedbackCorrectionText.value = "";
  feedbackStatus.value = "";
}

async function sendAnswerFeedback(): Promise<void> {
  if (!answer.value || !feedbackRating.value || isSubmittingFeedback.value) return;
  isSubmittingFeedback.value = true;
  feedbackStatus.value = "正在提交反馈…";
  try {
    const response = await submitAnswerFeedback(
      {
        task_id: answer.value.task_id,
        project_id: answer.value.project_id ?? undefined,
        query: answer.value.query,
        rating: feedbackRating.value,
        comment: feedbackComment.value.trim(),
        incorrect_citations: [...feedbackIncorrectCitations.value],
        citation_corrections: feedbackIncorrectCitations.value.map((citation) => ({
          citation,
          corrected_citation: feedbackCorrectionText.value.trim(),
        })),
      },
      selectedActorId.value || undefined,
    );
    feedbackStatus.value = response.status === "pending"
      ? "反馈已提交，等待人工确认后进入评测集"
      : `反馈已提交：${response.status}`;
  } catch (error) {
    feedbackStatus.value = `反馈提交失败：${readableError(error)}`;
  } finally {
    isSubmittingFeedback.value = false;
  }
}

function setRequestError(error: unknown, action: "bootstrap" | "search" | "index"): void {
  requestError.value = readableError(error);
  retryAction.value = action;
}

function buildKnowledgeNote(response: AgentResponse, title: string): string {
  const sourceEvidence = uniqueEvidence(evidenceForResponse(response));
  const citations = response.citations.length
    ? [...new Set(response.citations)].map((citation, index) => `${index + 1}. ${citation}`).join("\n")
    : "- No direct citation was returned.";
  const evidence = sourceEvidence.length
    ? sourceEvidence
        .map((hit) => `### ${sourceKind(hit.source_path)} · ${hit.source_path}\n\n${hit.content.trim()}`)
        .join("\n\n")
    : "暂无证据摘要。";
  const warning = response.warning ?? "请结合来源位置进行最终判断。";
  const keySteps = response.key_steps.length
    ? response.key_steps.map((step) => `- ${step}`).join("\n")
    : "- 结合证据来源继续复核";
  return `# ${title}

## 结论

${response.answer.trim()}

## 关键步骤

${keySteps}

## 证据来源

${citations}

## 证据摘要

${evidence}

## 复核提示

${warning}
`;
}

function buildIssueBody(response: AgentResponse): string {
  const citations = response.citations.length
    ? [...new Set(response.citations)].map((citation) => `- ${citation}`).join("\n")
    : "- 暂无直接引用";
  const nextSteps = response.report?.next_steps.length
    ? response.report.next_steps.map((step) => `- ${step}`).join("\n")
    : "- 请结合证据来源继续复核";
  return `## 问题背景

${response.query}

## 当前判断

${response.answer.trim()}

## 建议下一步

${nextSteps}

## 来源

${citations}
`;
}

function toggleExecutionDetails(event: Event): void {
  showExecutionDetails.value = (event.target as HTMLDetailsElement).open;
}

async function selectWorkspaceView(viewId: WorkspaceViewId): Promise<void> {
  activeView.value = viewId;
  if (viewId === "tasks") {
    await loadTaskRecords();
  }
}

function stopAgentProgress(): void {
  agentPhase.value = "";
}

async function copyText(key: string, text: string): Promise<void> {
  if (!text) return;
  try {
    if (navigator.clipboard && window.isSecureContext) {
      await navigator.clipboard.writeText(text);
    } else {
      const textarea = document.createElement("textarea");
      textarea.value = text;
      textarea.setAttribute("readonly", "true");
      textarea.style.position = "fixed";
      textarea.style.opacity = "0";
      document.body.appendChild(textarea);
      textarea.select();
      document.execCommand("copy");
      document.body.removeChild(textarea);
    }
    copiedKey.value = key;
    if (copyResetTimer) clearTimeout(copyResetTimer);
    copyResetTimer = setTimeout(() => {
      if (copiedKey.value === key) copiedKey.value = "";
    }, 1450);
  } catch {
    copiedKey.value = "";
  }
}

async function loadTaskRecords(): Promise<void> {
  if (isLoadingTasks.value) return;
  isLoadingTasks.value = true;
  taskLoadError.value = "";
  try {
    const response = await listAgentTasks(
      selectedProjectId.value || undefined,
      50,
      selectedActorId.value || undefined,
      taskStatusFilter.value === "all" ? undefined : taskStatusFilter.value,
      taskSortBy.value,
      taskSortOrder.value,
    );
    taskRecords.value = response.items;
    selectedTaskIds.value = selectedTaskIds.value.filter((taskId) =>
      response.items.some((task) => task.task_id === taskId),
    );
    if (selectedTask.value && !response.items.some((task) => task.task_id === selectedTask.value?.task_id)) {
      selectedTask.value = null;
    }
    backendHealth.value = "online";
    if (!selectedTask.value && response.items.length > 0) {
      await openTaskRecord(response.items[0].task_id);
    }
  } catch (error) {
    taskLoadError.value = readableError(error);
    backendHealth.value = "offline";
  } finally {
    isLoadingTasks.value = false;
  }
}

function toggleSelectAllTasks(): void {
  selectedTaskIds.value = allVisibleTasksSelected.value
    ? []
    : taskRecords.value.map((task) => task.task_id);
}

async function batchManageTasks(action: AgentTaskBatchAction): Promise<void> {
  if (isBatchingTasks.value || !can("agent")) return;
  const taskIds = action === "resume"
    ? selectedResumableTaskIds.value
    : selectedTaskIds.value;
  if (!taskIds.length) return;
  if (action === "rerun" && !window.confirm(`将重新运行 ${taskIds.length} 个任务并创建新的任务记录，是否继续？`)) {
    return;
  }
  isBatchingTasks.value = true;
  taskBatchStatus.value = "";
  taskLoadError.value = "";
  try {
    const response = await batchAgentTasks(
      taskIds,
      action,
      5,
      selectedActorId.value || undefined,
    );
    const successCount = response.items.length;
    const failureCount = response.failures.length;
    taskBatchStatus.value = failureCount
      ? `已处理 ${successCount} 个，${failureCount} 个失败：${response.failures[0]?.detail ?? "请查看任务状态"}`
      : `已处理 ${successCount} 个任务`;
    selectedTaskIds.value = [];
    await loadTaskRecords();
  } catch (error) {
    taskLoadError.value = readableError(error);
  } finally {
    isBatchingTasks.value = false;
  }
}

async function openTaskRecord(taskId: string): Promise<void> {
  if (taskActionId.value) return;
  taskActionId.value = taskId;
  taskLoadError.value = "";
  try {
    selectedTask.value = await getAgentTask(taskId, selectedActorId.value || undefined);
  } catch (error) {
    taskLoadError.value = readableError(error);
  } finally {
    taskActionId.value = "";
  }
}

async function resumeTaskRecord(taskId: string): Promise<void> {
  if (taskActionId.value || !can("agent")) return;
  taskActionId.value = taskId;
  taskLoadError.value = "";
  try {
    selectedTask.value = await resumeAgentTask(
      taskId,
      5,
      selectedActorId.value || undefined,
    );
    await loadTaskRecords();
  } catch (error) {
    taskLoadError.value = readableError(error);
  } finally {
    taskActionId.value = "";
  }
}

async function chooseExample(exampleQuery: string, projectId?: string): Promise<void> {
  query.value = exampleQuery;
  const targetProjectId = projectId ?? "sample-data";
  if (targetProjectId !== selectedProjectId.value) {
    selectedProjectId.value = targetProjectId;
    await handleProjectChange();
  }
}

async function switchToSuggestedProject(): Promise<void> {
  const targetProjectId = projectMismatch.value?.suggestedProjectId;
  if (!targetProjectId) return;
  selectedProjectId.value = targetProjectId;
  await handleProjectChange();
}

function showIndexPermissionNotice(): void {
  clearRequestError();
  backendHealth.value = "online";
  status.value = "后端在线，当前角色无索引权限";
}

async function refreshIndex() {
  if (isIndexing.value) return;
  if (!canIndex()) {
    showIndexPermissionNotice();
    return;
  }
  isIndexing.value = true;
  clearRequestError();
  status.value = "正在建立当前项目索引…";
  try {
    indexInfo.value = await indexSource(
      "sample-data",
      selectedProjectId.value || undefined,
      selectedActorId.value || undefined,
    );
    backendHealth.value = "online";
    clearRequestError();
    status.value = `已索引 ${indexInfo.value.document_count} 个文件、${indexInfo.value.chunk_count} 个 Chunk`;
  } catch (error) {
    backendHealth.value = "offline";
    setRequestError(error, "index");
    status.value = `后端未连接：${readableError(error)}`;
  } finally {
    isIndexing.value = false;
  }
}

async function search() {
  if (!query.value.trim() || isLoading.value || isIndexing.value) return;
  if (projectMismatch.value) {
    status.value = `当前项目与问题不匹配，请先切换到${projectMismatch.value.suggestedProject.name}。`;
    return;
  }
  clearRequestError();
  resetFeedback();
  isLoading.value = true;
  agentProgressSteps.value = [];
  status.value = "Agent 正在分类、检索并组织证据…";
  agentAbortController = new AbortController();
  try {
    const response = await streamAgent(
      query.value,
      "sample-data",
      5,
      selectedProjectId.value || undefined,
      selectedActorId.value || undefined,
      {
        signal: agentAbortController.signal,
        onProgress: (progress) => {
          agentProgressSteps.value = [...agentProgressSteps.value, progress];
          agentPhase.value = `${progress.step.name} · ${progress.step.detail}`;
          status.value = `Agent 正在执行：${progress.step.name}`;
        },
      },
    );
    backendHealth.value = "online";
    answer.value = response;
    const visibleEvidence = evidenceForResponse(response);
    results.value = visibleEvidence;
    noteTitle.value = query.value.trim().slice(0, 80) || "DevSage knowledge note";
    noteContent.value = buildKnowledgeNote(response, noteTitle.value);
    issueTitle.value = `[${categoryLabel(response.category)}] ${query.value.trim()}`.slice(0, 200);
    issueBody.value = buildIssueBody(response);
    pendingPreview.value = null;
    pendingCodePreview.value = null;
    pendingIssuePreview.value = null;
    issueWriteStatus.value = "";
    showExecutionDetails.value = false;
    clearRequestError();
    status.value = response.evidence_sufficient
      ? `找到 ${uniqueEvidence(visibleEvidence).length} 个来源的直接证据`
      : "证据不足，页面保留排查线索";
  } catch (error) {
    if (isAgentStreamCancelled(error)) {
      clearRequestError();
      status.value = "已取消本次 Agent 检索，可以修改问题后重新排查";
      return;
    }
    backendHealth.value = "offline";
    setRequestError(error, "search");
    status.value = `检索失败：${readableError(error)}`;
  } finally {
    stopAgentProgress();
    isLoading.value = false;
    agentAbortController = null;
  }
}

function cancelAgentSearch(): void {
  if (!agentAbortController) return;
  agentAbortController.abort();
  status.value = "正在取消 Agent 任务…";
}

async function retryLastRequest(): Promise<void> {
  if (retryAction.value === "search") {
    await search();
    return;
  }
  if (retryAction.value === "index") {
    await refreshIndex();
    return;
  }
  if (retryAction.value === "bootstrap") {
    clearRequestError();
    await checkBackendHealth();
    const loaded = await loadProjects();
    if (loaded) {
      await loadIndexStatus();
      if (!canIndex()) showIndexPermissionNotice();
    }
  }
}

async function createNotePreview() {
  if (!answer.value || !noteContent.value.trim() || !can("writeback_preview")) return;
  writebackStatus.value = "Generating a pending preview...";
  try {
    pendingPreview.value = await previewKnowledgeNote(
      noteTitle.value.trim() || "DevSage knowledge note",
      noteContent.value.trim(),
      noteTargetPath.value.trim(),
      answer.value.citations,
      selectedProjectId.value || undefined,
      selectedActorId.value || undefined,
    );
    writebackStatus.value = "Preview created. Review the diff before approval.";
  } catch (error) {
    writebackStatus.value = `Preview failed: ${error instanceof Error ? error.message : "unknown error"}`;
  }
}

async function approveNote() {
  if (!pendingPreview.value) return;
  writebackStatus.value = "Approving note...";
  try {
    pendingPreview.value = await approveKnowledgeNote(
      pendingPreview.value.preview_id,
      selectedActorId.value || undefined,
    );
    writebackStatus.value = "Approved and written to the staging directory.";
  } catch (error) {
    writebackStatus.value = `Approval failed: ${error instanceof Error ? error.message : "unknown error"}`;
  }
}

async function createCodePreview() {
  if (!codeContent.value.trim() || !can("code_write_preview")) return;
  codeWritebackStatus.value = "Generating a code change preview...";
  try {
    pendingCodePreview.value = await previewCodeChange(
      codeTargetPath.value.trim(),
      codeContent.value,
      answer.value?.citations ?? [],
      "sample-data",
      selectedProjectId.value || undefined,
      selectedActorId.value || undefined,
    );
    codeWritebackStatus.value = "Code preview created. Review the Diff before approval.";
  } catch (error) {
    codeWritebackStatus.value = `Code preview failed: ${error instanceof Error ? error.message : "unknown error"}`;
  }
}

async function approveCode() {
  if (!pendingCodePreview.value) return;
  codeWritebackStatus.value = "Approving code change...";
  try {
    pendingCodePreview.value = await approveCodeChange(
      pendingCodePreview.value.preview_id,
      selectedActorId.value || undefined,
    );
    codeWritebackStatus.value = "Code change approved and written.";
  } catch (error) {
    codeWritebackStatus.value = `Code approval failed: ${error instanceof Error ? error.message : "unknown error"}`;
  }
}

async function createIssuePreview() {
  if (!answer.value || !issueTitle.value.trim() || !issueBody.value.trim() || !can("issue_write_preview")) return;
  issueWriteStatus.value = "正在生成 Issue 草稿预览…";
  try {
    pendingIssuePreview.value = await previewIssueWrite(
      issueTitle.value.trim(),
      issueBody.value.trim(),
      issueLabels.value.split(",").map((label) => label.trim()).filter(Boolean),
      selectedProjectId.value || undefined,
      selectedActorId.value || undefined,
    );
    issueWriteStatus.value = "预览已生成；尚未发送到外部 Issue 平台。";
  } catch (error) {
    issueWriteStatus.value = `Issue 预览失败：${error instanceof Error ? error.message : "未知错误"}`;
  }
}

async function approveIssue() {
  if (!pendingIssuePreview.value) return;
  issueWriteStatus.value = "正在提交 Issue…";
  try {
    pendingIssuePreview.value = await approveIssueWrite(
      pendingIssuePreview.value.preview_id,
      selectedActorId.value || undefined,
    );
    issueWriteStatus.value = "Issue 已提交。";
  } catch (error) {
    issueWriteStatus.value = `Issue 提交失败：${error instanceof Error ? error.message : "未知错误"}`;
  }
}

async function loadProjects(): Promise<boolean> {
  try {
    const response = await listProjects();
    backendHealth.value = "online";
    projects.value = response.items;
    if (!projects.value.some((project) => project.project_id === selectedProjectId.value)) {
      selectedProjectId.value = projects.value[0]?.project_id ?? "sample-data";
    }
    const project = projects.value.find((item) => item.project_id === selectedProjectId.value);
    if (project && !project.members.some((member) => member.actor_id === selectedActorId.value)) {
      selectedActorId.value = project.members[0]?.actor_id ?? "local-demo";
    }
    clearRequestError();
    return true;
  } catch (error) {
    backendHealth.value = "offline";
    setRequestError(error, "bootstrap");
    status.value = `项目列表未连接：${readableError(error)}`;
    return false;
  }
}

async function loadIndexStatus(): Promise<void> {
  if (!selectedProjectId.value) return;
  try {
    const info = await getIndexStatus(selectedProjectId.value, selectedActorId.value || undefined);
    indexInfo.value = info;
    backendHealth.value = "online";
    status.value = info.indexed
      ? `已读取最新索引：${info.document_count} 个文件、${info.chunk_count} 个 Chunk`
      : "当前项目尚未建立索引，可点击按钮建立快照";
  } catch {
    indexInfo.value = null;
  }
}

function resetScopeState() {
  answer.value = null;
  results.value = [];
  resetFeedback();
  indexInfo.value = null;
  pendingPreview.value = null;
  pendingCodePreview.value = null;
  pendingIssuePreview.value = null;
  writebackStatus.value = "";
  codeWritebackStatus.value = "";
  issueWriteStatus.value = "";
  taskRecords.value = [];
  selectedTask.value = null;
  taskLoadError.value = "";
  selectedTaskIds.value = [];
  taskBatchStatus.value = "";
}

async function handleProjectChange() {
  const project = projects.value.find((item) => item.project_id === selectedProjectId.value);
  if (project && !project.members.some((member) => member.actor_id === selectedActorId.value)) {
    selectedActorId.value = project.members[0]?.actor_id ?? "local-demo";
  }
  resetScopeState();
  clearRequestError();
  status.value = "正在切换项目并读取最新索引状态…";
  await loadIndexStatus();
  if (!canIndex()) showIndexPermissionNotice();
}

async function handleActorChange() {
  resetScopeState();
  clearRequestError();
  status.value = "正在切换本地角色并读取最新索引状态…";
  await loadIndexStatus();
  if (!canIndex()) showIndexPermissionNotice();
}

async function checkBackendHealth() {
  try {
    const response = await getHealth();
    healthDetails.value = response;
    backendHealth.value = response.status === "ok" ? "online" : "offline";
  } catch {
    healthDetails.value = null;
    backendHealth.value = "offline";
  }
}

async function submitLogin() {
  if (isLoggingIn.value) return;
  isLoggingIn.value = true;
  loginStatus.value = "正在登录…";
  try {
    const response = await login(loginUsername.value.trim(), loginPassword.value);
    setAuthToken(response.access_token);
    authToken.value = response.access_token;
    selectedActorId.value = response.actor_id;
    authUsername.value = response.username;
    loginPassword.value = "";
    loginStatus.value = `已登录 ${response.username}`;
    const loaded = await loadProjects();
    if (loaded) {
      await loadIndexStatus();
      if (!canIndex()) showIndexPermissionNotice();
    }
  } catch (error) {
    loginStatus.value = `登录失败：${readableError(error)}`;
  } finally {
    isLoggingIn.value = false;
  }
}

function logout() {
  setAuthToken("");
  authToken.value = "";
  authUsername.value = "";
  loginPassword.value = "";
  resetScopeState();
  status.value = "已退出登录";
}

onMounted(async () => {
  await checkBackendHealth();
  if (requiresLogin.value) {
    status.value = "后端已启用正式认证，请先登录";
    return;
  }
  const loaded = await loadProjects();
  if (loaded) {
    await loadIndexStatus();
    if (!canIndex()) showIndexPermissionNotice();
  }
});
</script>

<template>
  <main v-if="requiresLogin" class="login-shell">
    <form class="login-card" @submit.prevent="submitLogin">
      <div class="login-card-heading">
        <span class="eyebrow">DEVSAGE · SECURE ACCESS</span>
        <strong>正式身份认证</strong>
      </div>
      <p>当前后端已开启 Bearer Token 认证，登录后才能访问项目和检索能力。</p>
      <label class="field-label">
        用户名
        <input v-model="loginUsername" autocomplete="username" aria-label="用户名" required :disabled="isLoggingIn" />
      </label>
      <label class="field-label">
        密码
        <input v-model="loginPassword" type="password" autocomplete="current-password" aria-label="密码" required :disabled="isLoggingIn" />
      </label>
      <button type="submit" class="primary-button" :disabled="isLoggingIn">{{ isLoggingIn ? "登录中…" : "登录" }}</button>
      <small v-if="loginStatus" class="writeback-status" role="status" aria-live="polite">{{ loginStatus }}</small>
    </form>
  </main>

  <div v-else class="rd-app">
    <aside class="rd-side" aria-label="DevSage 平台导航">
      <div class="rd-brand">
        <span class="rd-brand-mark" aria-hidden="true">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round">
            <path d="M4 6.5A2.5 2.5 0 0 1 6.5 4H12v16H6.5A2.5 2.5 0 0 1 4 17.5Z" />
            <path d="M20 6.5A2.5 2.5 0 0 0 17.5 4H12v16h5.5a2.5 2.5 0 0 0 2.5-2.5Z" />
          </svg>
        </span>
        <div class="rd-brand-text">
          <strong>DevSage</strong>
          <small>DevMind 个人模式</small>
        </div>
      </div>

      <div>
        <div class="rd-nav-group-label">工作区视图</div>
        <nav class="rd-nav" aria-label="工作台页面">
          <button
            v-for="view in workspaceViews"
            :key="view.id"
            type="button"
            class="rd-nav-item"
            :class="{ active: activeView === view.id }"
            :aria-current="activeView === view.id ? 'page' : undefined"
            @click="selectWorkspaceView(view.id)"
          >
            <span class="rd-nav-icon" aria-hidden="true">{{ view.icon }}</span>
            <span class="rd-nav-copy">
              <strong>{{ view.label }}</strong>
              <small>{{ view.description }}</small>
            </span>
          </button>
        </nav>
      </div>

      <div class="rd-side-foot">
        <span class="eyebrow">SAFETY BOUNDARY</span>
        <p>DevSage 负责平台底座，DevMind 负责个人知识问答。答案先读证据，写回必须经过预览与审批。</p>
      </div>
    </aside>

    <div class="rd-main">
      <header class="rd-topbar">
        <div class="rd-crumb">
          <span>DevSage</span>
          <span aria-hidden="true">›</span>
          <b>{{ activeViewMeta.label }}</b>
          <span class="phase-badge">DevMind · Agentic RAG</span>
        </div>
        <div class="rd-top-right">
          <span class="health-badge" :class="`health-${backendHealth}`" aria-live="polite">
            <i class="rd-dot" aria-hidden="true"></i>
            <span>后端：{{ backendHealth === "checking" ? "检查中" : backendHealth === "online" ? "在线" : "离线" }}</span>
          </span>
          <span v-if="healthDetails?.auth_enabled" class="auth-badge">
            已认证 · {{ authUsername || selectedActorId }}
          </span>
          <button v-if="healthDetails?.auth_enabled" type="button" class="secondary-button" @click="logout">
            退出登录
          </button>
        </div>
      </header>

      <div class="rd-body">
        <div class="rd-head-row">
          <div>
            <span class="eyebrow">{{ activeViewMeta.label }}</span>
            <h1 class="rd-h1">{{ activeView === "workspace" ? "DevMind 研发助手" : activeViewMeta.label }}</h1>
            <p class="rd-sub">
              {{ activeView === "workspace"
                ? "检索 Obsidian、项目文档、代码、Git 和 Issue，返回带直接引用的技术答案与可执行排查报告。"
                : activeViewMeta.description }}
            </p>
          </div>
          <span class="rd-head-meta">当前项目：{{ currentProject?.name ?? "等待连接" }}</span>
        </div>

        <div class="workspace-shell">
          <div class="workspace-main">
            <div v-if="activeView === 'workspace'" class="workspace-query">
              <div class="toolbar-card">
                <label class="project-picker">
                  项目
                  <select v-model="selectedProjectId" @change="handleProjectChange" aria-label="选择项目">
                    <option v-for="project in projects" :key="project.project_id" :value="project.project_id">
                      {{ project.name }}
                    </option>
                  </select>
                </label>
                <label v-if="currentProject?.members.length" class="actor-picker">
                  角色
                  <select v-model="selectedActorId" @change="handleActorChange" aria-label="选择本地角色" :disabled="Boolean(healthDetails?.auth_enabled)">
                    <option v-for="member in currentProject.members" :key="member.actor_id" :value="member.actor_id">
                      {{ member.actor_id }} · {{ member.role }}
                    </option>
                  </select>
                </label>
                <span v-if="currentMember" class="capability-badge">
                  {{ currentMember.role }}：{{ currentMember.actions.length }} 项能力
                </span>
                <span v-if="currentProject?.read_only" class="readonly-badge">
                  外部只读 · {{ currentProject.source_kind === "obsidian_vault" ? "Obsidian Vault" : "只读源" }}
                </span>
                <button type="button" class="rd-btn is-mint" @click="refreshIndex" :disabled="!canIndex() || isIndexing">
                  {{ isIndexing ? "索引中…" : "重新索引当前项目" }}
                </button>
                <div class="toolbar-meta-row">
                  <span v-if="healthDetails" class="health-details">
                    {{ healthDetails.storage ?? "memory" }} · Embedding {{ healthDetails.embedding_provider ?? "unknown" }} · AI {{ healthDetails.answer_generation_model ?? "offline-rules" }} · Issue {{ healthDetails.external_issue_configured ? "已配置" : "未配置" }}
                  </span>
                  <span class="toolbar-status">{{ status }}</span>
                  <span v-if="indexSummary" class="index-count">{{ indexSummary }}</span>
                </div>
              </div>

              <form class="search-box" @submit.prevent="search">
                <input
                  v-model="query"
                  placeholder="例如：8080 端口被占用，应该怎么排查？"
                  aria-label="研发问题"
                />
                <button type="submit" :disabled="isLoading || isIndexing">
                  {{ isIndexing ? "索引中…" : isLoading ? "检索中…" : "开始排查" }}
                </button>
              </form>

              <div v-if="isLoading" class="sb-atp-wrap" role="status" aria-live="polite">
                <div class="sb-atp">
                  <div class="sb-atp-in">
                    <span class="sb-atp-dot" aria-hidden="true"></span>
                    <span class="sb-atp-text">{{ agentPhase || "Agent 正在检索与推演…" }}</span>
                    <span class="sb-atp-meta">SSE · 已完成 {{ agentProgressSteps.length }} 步</span>
                  </div>
                </div>
                <button type="button" class="secondary-button" @click="cancelAgentSearch">
                  取消任务
                </button>
              </div>

      <div v-if="requestError" class="request-error" role="alert">
        <div>
          <strong>{{ retryAction === "search" ? "检索没有完成" : "后端连接没有完成" }}</strong>
          <span>{{ requestError }}</span>
        </div>
        <button
          type="button"
          class="secondary-button"
          :disabled="isLoading || isIndexing"
          @click="retryLastRequest"
        >
          重新尝试
        </button>
      </div>

      <div v-if="projectMismatch" class="project-mismatch" role="alert">
        <div>
          <strong>检索范围提醒</strong>
          <span>当前项目是“{{ currentProject?.name }}”，但这个问题更像属于“{{ projectMismatch.suggestedProject.name }}”。</span>
        </div>
        <button type="button" class="secondary-button" @click="switchToSuggestedProject">
          切换到{{ projectMismatch.suggestedProject.name }}
        </button>
      </div>

      <section class="example-prompts" aria-label="知识库问题示例">
        <div class="example-prompts-heading">
          <strong>从知识库试试</strong>
          <span>点击示例会自动切换到对应项目，再点击“开始排查”</span>
        </div>
        <div class="example-group-list">
          <div v-for="group in exampleGroups" :key="group.label" class="example-group">
            <div class="example-group-label">
              <span class="example-group-icon" :class="`example-group-icon-${group.tone}`" aria-hidden="true">{{ group.icon }}</span>
              <span>{{ group.label }}</span>
            </div>
            <div class="prompt-chip-row">
              <button
                v-for="example in group.examples"
                :key="example.query"
                type="button"
                class="prompt-chip"
                @click="chooseExample(example.query, example.projectId)"
              >
                {{ example.label }}
              </button>
            </div>
          </div>
        </div>
      </section>

      <section v-if="currentProject?.read_only" class="vault-project-card" aria-label="Obsidian Vault 项目状态">
        <div class="vault-project-head">
          <div>
            <span class="eyebrow">External knowledge source</span>
            <h2>{{ currentProject.name }}</h2>
          </div>
          <span class="status-pill">只读保护</span>
        </div>
        <p>当前页面只读取 Vault 内容，所有索引快照保存在 DevSage 自己的 data 目录，不会在 Vault 内创建或修改文件。</p>
        <div class="vault-project-facts">
          <span>项目：{{ currentProject.source_root }}</span>
          <span>角色：{{ currentMember?.role ?? "vault_viewer" }}</span>
          <span>过滤：.obsidian · cache · build · node_modules</span>
          <span v-if="indexSummary">{{ indexSummary.replace("files", "文件").replace("chunks", "Chunk") }}</span>
        </div>
      </section>

      <section v-if="answer" class="results" aria-live="polite">
        <article class="answer-card">
          <div class="result-meta">
            <div class="result-meta-left">
              <strong>回答</strong>
              <span>{{ categoryLabel(answer.category) }} · {{ answer.status }} · 项目 {{ answer.project_id ?? "兼容 source_root" }}</span>
            </div>
            <button
              type="button"
              class="sb-copy-btn"
              :class="{ 'is-ok': copiedKey === 'answer' }"
              @click="copyText('answer', answer.answer)"
            >
              <span class="sb-copy-ic" aria-hidden="true">{{ copiedKey === 'answer' ? '✓' : '⧉' }}</span>
              <span>{{ copiedKey === 'answer' ? '已复制' : '复制答案' }}</span>
            </button>
          </div>
          <div class="generation-status" :class="`generation-${answer.generation_mode}`">
            {{ generationLabel(answer.generation_mode, answer.generation_model) }}
          </div>
          <div class="markdown-content answer-markdown">
            <template v-for="(block, index) in answerBlocks" :key="`answer-block-${index}`">
              <h3 v-if="block.type === 'heading'" v-html="block.html"></h3>
              <p v-else-if="block.type === 'paragraph'" v-html="block.html"></p>
              <blockquote v-else-if="block.type === 'quote'" v-html="block.html"></blockquote>
              <component v-else-if="block.type === 'list'" :is="block.ordered ? 'ol' : 'ul'">
                <li v-for="(item, itemIndex) in block.items" :key="`answer-item-${index}-${itemIndex}`" v-html="item"></li>
              </component>
              <div v-else-if="block.type === 'code'" class="code-block-wrap">
                <div class="code-block-bar">
                  <button
                    type="button"
                    class="sb-copy-btn is-dark"
                    :class="{ 'is-ok': copiedKey === `answer-code-${index}` }"
                    @click="copyText(`answer-code-${index}`, block.code)"
                  >
                    <span class="sb-copy-ic" aria-hidden="true">{{ copiedKey === `answer-code-${index}` ? '✓' : '⧉' }}</span>
                    <span>{{ copiedKey === `answer-code-${index}` ? '已复制' : '复制代码' }}</span>
                  </button>
                </div>
                <pre><code>{{ block.code }}</code></pre>
              </div>
            </template>
          </div>
          <section v-if="keySteps.length" class="key-steps" aria-labelledby="key-steps-heading">
            <div class="subsection-heading">
              <span class="eyebrow">NEXT STEPS</span>
              <h3 id="key-steps-heading">关键步骤</h3>
            </div>
            <ol class="key-step-list">
              <li v-for="(step, index) in keySteps" :key="`key-step-${index}`">
                <span class="key-step-number">{{ index + 1 }}</span>
                <span>{{ step }}</span>
              </li>
            </ol>
          </section>
          <small v-if="answer.warning" class="warning">{{ answer.warning }}</small>
          <small v-if="answer.generation_warning" class="generation-warning">
            {{ answer.generation_warning }}。当前答案仍来自已检索证据，未使用未经验证的模型内容。
          </small>
        </article>

        <article class="feedback-card" aria-label="答案反馈与引用纠错">
          <div class="result-meta">
            <strong>答案反馈与引用纠错</strong>
            <span>人工确认后回流评测集</span>
          </div>
          <div class="feedback-actions">
            <button
              type="button"
              class="secondary-button"
              :class="{ 'feedback-selected': feedbackRating === 'helpful' }"
              :disabled="isSubmittingFeedback"
              @click="feedbackRating = 'helpful'; sendAnswerFeedback()"
            >
              答案有帮助
            </button>
            <button
              type="button"
              class="secondary-button"
              :class="{ 'feedback-selected': feedbackRating === 'needs_revision' }"
              :disabled="isSubmittingFeedback"
              @click="feedbackRating = 'needs_revision'"
            >
              需要修正
            </button>
          </div>
          <template v-if="feedbackRating === 'needs_revision'">
            <label class="field-label" for="feedback-comment">
              问题说明
              <textarea
                id="feedback-comment"
                v-model="feedbackComment"
                rows="3"
                placeholder="例如：结论没有回答端口冲突的处理顺序"
              ></textarea>
            </label>
            <fieldset class="feedback-fieldset">
              <legend>错误引用（可选）</legend>
              <label v-for="evidence in evidenceView" :key="`feedback-${evidence.citation}`" class="feedback-citation-option">
                <input v-model="feedbackIncorrectCitations" type="checkbox" :value="evidence.citation">
                <span>{{ evidence.source_path }} · L{{ evidence.start_line }}-L{{ evidence.end_line }}</span>
              </label>
              <small v-if="!evidenceView.length" class="field-help">当前答案没有可标记的直接引用。</small>
            </fieldset>
            <label class="field-label" for="feedback-correction">
              正确引用（可选）
              <textarea
                id="feedback-correction"
                v-model="feedbackCorrectionText"
                rows="2"
                placeholder="填写正确文件路径或文件路径:行号"
              ></textarea>
            </label>
            <div class="feedback-submit-row">
              <button type="button" :disabled="isSubmittingFeedback" @click="sendAnswerFeedback">
                {{ isSubmittingFeedback ? "提交中…" : "提交修正反馈" }}
              </button>
            </div>
          </template>
          <small v-if="feedbackStatus" class="feedback-status" role="status">{{ feedbackStatus }}</small>
        </article>

        <section class="evidence-section" aria-labelledby="evidence-heading">
          <div class="section-heading">
            <div>
              <span class="eyebrow">GROUNDING</span>
              <h2 id="evidence-heading">引用证据</h2>
            </div>
            <span>{{ evidenceView.length }} 条直接证据</span>
          </div>
          <div class="evidence-grid">
            <article v-for="evidence in evidenceView" :key="evidence.citation" class="evidence-card">
              <div class="evidence-card-head">
                <span class="source-kind">{{ evidence.kind }}</span>
                <span class="evidence-score">{{ evidence.score.toFixed(3) }}</span>
              </div>
              <strong class="evidence-path">{{ evidence.source_path }}</strong>
              <small class="evidence-citation">{{ answer.source_root }}/{{ evidence.source_path }} · L{{ evidence.start_line }}-L{{ evidence.end_line }}</small>
              <div class="markdown-content evidence-markdown">
                <template v-for="(block, index) in evidence.blocks" :key="`evidence-block-${index}`">
                  <h4 v-if="block.type === 'heading'" v-html="block.html"></h4>
                  <p v-else-if="block.type === 'paragraph'" v-html="block.html"></p>
                  <blockquote v-else-if="block.type === 'quote'" v-html="block.html"></blockquote>
                  <component v-else-if="block.type === 'list'" :is="block.ordered ? 'ol' : 'ul'">
                    <li v-for="(item, itemIndex) in block.items" :key="`evidence-item-${index}-${itemIndex}`" v-html="item"></li>
                  </component>
                  <div v-else-if="block.type === 'code'" class="code-block-wrap">
                    <div class="code-block-bar">
                      <button
                        type="button"
                        class="sb-copy-btn is-dark"
                        :class="{ 'is-ok': copiedKey === `ev-${evidence.citation}-${index}` }"
                        @click="copyText(`ev-${evidence.citation}-${index}`, block.code)"
                      >
                        <span class="sb-copy-ic" aria-hidden="true">{{ copiedKey === `ev-${evidence.citation}-${index}` ? '✓' : '⧉' }}</span>
                        <span>{{ copiedKey === `ev-${evidence.citation}-${index}` ? '已复制' : '复制代码' }}</span>
                      </button>
                    </div>
                    <pre><code>{{ block.code }}</code></pre>
                  </div>
                </template>
              </div>
              <small class="matched-terms">匹配：{{ evidence.matched_terms.join("、") || "向量候选" }}</small>
            </article>
          </div>
        </section>

        <details class="execution-details" :open="showExecutionDetails" @toggle="toggleExecutionDetails">
          <summary>检索过程与调试信息 · {{ answer.tool_calls.length }} 个工具 · {{ answer.steps.length }} 个步骤</summary>
          <div class="tool-tags">
            <span v-for="tool in answer.tool_calls" :key="tool" class="tool-tag">{{ tool }}</span>
          </div>
          <small>
            工具重试：{{ answer.tool_retry_count }} 次 · Token 估算：{{ answer.usage.total_token_estimate }} ·
            Agent {{ answer.usage.runtime_ms }}ms
            <span v-if="answer.generation_runtime_ms > 0"> · 模型生成 {{ answer.generation_runtime_ms }}ms</span>
          </small>
          <ol class="agent-steps">
            <li v-for="step in answer.steps" :key="`${step.name}-${step.status}`">
              <strong>{{ step.name }}</strong> · {{ step.status }} · {{ step.detail }}
            </li>
          </ol>
        </details>

        <article v-if="answer.report" class="report-card">
          <div class="result-meta">
            <strong>结构化排查报告</strong>
            <span>{{ answer.report.findings.length }} 类来源</span>
          </div>
          <p>{{ answer.report.summary }}</p>
          <div v-for="finding in answer.report.findings" :key="finding.source_type" class="finding">
            <strong>{{ finding.source_type }}</strong>
            <ul>
              <li v-for="(snippet, index) in finding.snippets" :key="`${finding.source_type}-${index}`">
                {{ snippet }}
              </li>
            </ul>
          </div>
          <div class="next-steps">
            <strong>建议下一步</strong>
            <ol>
              <li v-for="step in answer.report.next_steps" :key="step">{{ step }}</li>
            </ol>
          </div>
        </article>

        <article class="writeback-card">
          <div class="result-meta">
            <strong>Knowledge note preview and approval</strong>
            <span v-if="pendingPreview">{{ pendingPreview.status }}</span>
          </div>
          <p class="writeback-hint">已自动整理为“结论 → 来源 → 证据摘要 → 复核提示”，你可以在审批前继续编辑。</p>
          <label class="field-label">
            Title
            <input v-model="noteTitle" aria-label="Knowledge note title" />
          </label>
          <label class="field-label">
            Target path
            <input v-model="noteTargetPath" aria-label="Knowledge note target path" />
          </label>
          <label class="field-label">
            Content
            <textarea v-model="noteContent" rows="8" aria-label="Knowledge note content"></textarea>
          </label>
          <div class="writeback-actions">
            <button type="button" @click="createNotePreview" :disabled="!noteContent.trim() || !can('writeback_preview')">
              Generate preview
            </button>
            <button
              v-if="pendingPreview && pendingPreview.status === 'pending'"
              type="button"
              @click="approveNote"
              :disabled="!can('writeback_approve')"
            >
              Approve and write
            </button>
          </div>
          <small v-if="writebackStatus" class="writeback-status">{{ writebackStatus }}</small>
          <div v-if="pendingPreview" class="diff-summary">
            <small>
              {{ pendingPreview.diff.operation }} · +{{ pendingPreview.diff.additions }} / -{{ pendingPreview.diff.deletions }} · {{ pendingPreview.target_path }}
            </small>
            <pre>{{ pendingPreview.diff.unified_diff.join("\n") }}</pre>
          </div>
        </article>

        <template v-if="canIssueWrite">
        <article class="issue-writeback-card">
          <div class="result-meta">
            <strong>External Issue preview and approval</strong>
            <span v-if="pendingIssuePreview" class="status-pill">{{ pendingIssuePreview.status }}</span>
          </div>
          <p class="approval-hint">
            先把当前排查结果整理成 Issue 草稿；预览不会联网，只有 operator 审批后才会尝试发送到外部平台。
          </p>
          <div v-if="!can('issue_write_preview')" class="locked-state">
            当前角色没有 Issue 写入权限。请切换到 operator，或仅保留检索和阅读。
          </div>
          <template v-else>
            <label class="field-label">
              Issue title
              <input v-model="issueTitle" aria-label="Issue title" />
            </label>
            <label class="field-label">
              Labels <span class="field-help">用英文逗号分隔</span>
              <input v-model="issueLabels" aria-label="Issue labels" />
            </label>
            <label class="field-label">
              Issue body
              <textarea v-model="issueBody" rows="9" aria-label="Issue body"></textarea>
            </label>
            <div class="writeback-actions">
              <button type="button" @click="createIssuePreview" :disabled="!issueTitle.trim() || !issueBody.trim()">
                Generate Issue preview
              </button>
              <button
                v-if="pendingIssuePreview && pendingIssuePreview.status === 'pending'"
                type="button"
                @click="approveIssue"
                :disabled="!can('issue_write_approve')"
              >
                Approve and submit
              </button>
            </div>
            <small v-if="issueWriteStatus" class="writeback-status">{{ issueWriteStatus }}</small>
            <div v-if="pendingIssuePreview" class="issue-preview-summary">
              <span>状态：{{ pendingIssuePreview.status }}</span>
              <a v-if="pendingIssuePreview.remote_url" :href="pendingIssuePreview.remote_url" target="_blank" rel="noreferrer noopener">
                打开远程 Issue #{{ pendingIssuePreview.remote_number }}
              </a>
            </div>
          </template>
        </article>

        </template>
        <details v-else class="locked-writeback-card">
          <summary>External Issue 写回（当前角色不可用）</summary>
          <div class="locked-state">
            当前角色没有 Issue 写入权限；只保留检索和阅读，不会向外部 Issue 平台发送内容。
          </div>
        </details>

        <template v-if="canCodeWrite">
        <article class="code-writeback-card">
          <div class="result-meta">
            <strong>Code change preview and approval</strong>
            <span v-if="pendingCodePreview">{{ pendingCodePreview.status }}</span>
          </div>
          <p class="approval-hint">
            只允许修改当前项目内已有文件；预览不会写盘，批准前会再次校验文件 Hash。
          </p>
          <label class="field-label">
            Target file
            <input v-model="codeTargetPath" aria-label="Code change target file" />
          </label>
          <label class="field-label">
            Complete proposed file content
            <textarea v-model="codeContent" rows="10" aria-label="Proposed code content"></textarea>
          </label>
          <div class="writeback-actions">
            <button type="button" @click="createCodePreview" :disabled="!codeContent.trim() || !can('code_write_preview')">
              Generate code preview
            </button>
            <button
              v-if="pendingCodePreview && pendingCodePreview.status === 'pending'"
              type="button"
              @click="approveCode"
              :disabled="!can('code_write_approve')"
            >
              Approve code change
            </button>
          </div>
          <small v-if="codeWritebackStatus" class="writeback-status">{{ codeWritebackStatus }}</small>
          <div v-if="pendingCodePreview" class="diff-summary">
            <small>
              {{ pendingCodePreview.diff.operation }} · +{{ pendingCodePreview.diff.additions }} / -{{ pendingCodePreview.diff.deletions }} · {{ pendingCodePreview.target_path }}
            </small>
            <pre>{{ pendingCodePreview.diff.unified_diff.join("\n") }}</pre>
          </div>
        </article>

        </template>
        <details v-else class="locked-writeback-card">
          <summary>代码修改写回（当前角色不可用）</summary>
          <div class="locked-state">
            当前角色没有代码写入权限；只读项目不会修改源文件或 Vault 内容。
          </div>
        </details>

      </section>
      <p v-else class="empty-state">输入问题后查看带来源引用的检索证据。</p>
          </div>

          <section v-else-if="activeView === 'tasks'" class="task-history-page" aria-label="Agent 任务记录">
            <div class="task-history-toolbar">
              <div>
                <span class="eyebrow">TASK HISTORY</span>
                <h3>已持久化的 Agent 任务</h3>
                <p>按当前项目查看排查记录；打开任务可回看答案、引用和执行步骤。</p>
              </div>
              <button type="button" class="secondary-button" @click="loadTaskRecords" :disabled="isLoadingTasks">
                {{ isLoadingTasks ? "读取中…" : "刷新记录" }}
              </button>
            </div>

            <div class="task-filter-bar" aria-label="任务筛选与排序">
              <label>
                <span>状态</span>
                <select v-model="taskStatusFilter" aria-label="任务状态筛选" @change="loadTaskRecords">
                  <option v-for="option in taskStatusOptions" :key="option.value" :value="option.value">{{ option.label }}</option>
                </select>
              </label>
              <label>
                <span>排序</span>
                <select v-model="taskSortBy" aria-label="任务排序字段" @change="loadTaskRecords">
                  <option value="updated_at">最新更新时间</option>
                  <option value="runtime_ms">耗时</option>
                </select>
              </label>
              <label>
                <span>顺序</span>
                <select v-model="taskSortOrder" aria-label="任务排序顺序" @change="loadTaskRecords">
                  <option value="desc">从高到低 / 最新</option>
                  <option value="asc">从低到高 / 最早</option>
                </select>
              </label>
              <span class="task-filter-count">当前列表 {{ taskRecords.length }} 条</span>
            </div>

            <div v-if="can('agent') && taskRecords.length" class="task-batch-toolbar">
              <button type="button" class="secondary-button" @click="toggleSelectAllTasks">
                {{ allVisibleTasksSelected ? "清除选择" : "全选当前列表" }}
              </button>
              <span>已选择 {{ selectedTaskIds.length }} 条</span>
              <button type="button" @click="batchManageTasks('resume')" :disabled="isBatchingTasks || !selectedResumableTaskIds.length">
                {{ isBatchingTasks ? "处理中…" : `批量恢复（${selectedResumableTaskIds.length}）` }}
              </button>
              <button type="button" class="secondary-button" @click="batchManageTasks('rerun')" :disabled="isBatchingTasks || !selectedTaskIds.length">
                批量重新运行
              </button>
              <span v-if="taskBatchStatus" class="task-batch-status" role="status">{{ taskBatchStatus }}</span>
            </div>

            <div v-if="isLoadingTasks" class="task-state-card" role="status">正在读取任务记录…</div>
            <div v-else-if="taskLoadError" class="task-state-card task-state-error" role="alert">
              <strong>任务记录读取失败</strong>
              <span>{{ taskLoadError }}</span>
              <button type="button" class="secondary-button" @click="loadTaskRecords">重新尝试</button>
            </div>
            <div v-else-if="!taskRecords.length" class="task-state-card">
              <strong>当前项目还没有持久化任务</strong>
              <span>回到工作台提交一次问题，完成后的 Agent 任务会自动出现在这里。</span>
              <button type="button" @click="selectWorkspaceView('workspace')">返回工作台</button>
            </div>
            <div v-else class="task-history-layout">
              <div class="task-record-list">
                <article
                  v-for="task in taskRecords"
                  :key="task.task_id"
                  class="task-record-card"
                  :class="{ selected: selectedTask?.task_id === task.task_id }"
                  @click="openTaskRecord(task.task_id)"
                >
                  <div class="task-record-head">
                    <label v-if="can('agent')" class="task-select-control" @click.stop>
                      <input v-model="selectedTaskIds" type="checkbox" :value="task.task_id" :aria-label="`选择任务 ${task.task_id}`">
                      <span>选择</span>
                    </label>
                    <span class="task-status" :class="`task-status-${task.status}`">{{ task.status }}</span>
                    <small>{{ task.category }}</small>
                  </div>
                  <strong>{{ task.query }}</strong>
                  <small class="task-record-id">{{ task.task_id }} · {{ task.runtime_ms }}ms</small>
                  <div class="task-record-meta">
                    <span>{{ task.step_count }} 步骤</span>
                    <span>{{ task.tool_calls }} 工具</span>
                    <span>{{ task.evidence_count }} 条证据</span>
                  </div>
                  <div class="task-record-actions" @click.stop>
                    <button type="button" class="secondary-button" @click="openTaskRecord(task.task_id)" :disabled="Boolean(taskActionId)">
                      {{ taskActionId === task.task_id ? "打开中…" : selectedTask?.task_id === task.task_id ? "正在查看" : "查看详情" }}
                    </button>
                    <button v-if="task.resumable && can('agent')" type="button" @click="resumeTaskRecord(task.task_id)" :disabled="Boolean(taskActionId)">
                      {{ taskActionId === task.task_id ? "恢复中…" : "恢复任务" }}
                    </button>
                  </div>
                </article>
              </div>

              <article v-if="selectedTask" class="task-detail-card">
                <div class="result-meta">
                  <div class="result-meta-left">
                    <strong>任务详情</strong>
                    <span>{{ selectedTask.status }} · {{ selectedTask.task_id }}</span>
                  </div>
                  <button
                    type="button"
                    class="sb-copy-btn"
                    :class="{ 'is-ok': copiedKey === `task-${selectedTask.task_id}` }"
                    @click="copyText(`task-${selectedTask.task_id}`, selectedTask.answer)"
                  >
                    <span class="sb-copy-ic" aria-hidden="true">{{ copiedKey === `task-${selectedTask.task_id}` ? '✓' : '⧉' }}</span>
                    <span>{{ copiedKey === `task-${selectedTask.task_id}` ? '已复制' : '复制答案' }}</span>
                  </button>
                </div>
                <h3>{{ selectedTask.query }}</h3>
                <div class="markdown-content task-detail-answer">
                  <template v-for="(block, index) in selectedTaskBlocks" :key="`task-answer-${index}`">
                    <h4 v-if="block.type === 'heading'" v-html="block.html"></h4>
                    <p v-else-if="block.type === 'paragraph'" v-html="block.html"></p>
                    <blockquote v-else-if="block.type === 'quote'" v-html="block.html"></blockquote>
                    <component v-else-if="block.type === 'list'" :is="block.ordered ? 'ol' : 'ul'">
                      <li v-for="(item, itemIndex) in block.items" :key="`task-item-${index}-${itemIndex}`" v-html="item"></li>
                    </component>
                    <div v-else-if="block.type === 'code'" class="code-block-wrap">
                      <div class="code-block-bar">
                        <button
                          type="button"
                          class="sb-copy-btn is-dark"
                          :class="{ 'is-ok': copiedKey === `task-code-${index}` }"
                          @click="copyText(`task-code-${index}`, block.code)"
                        >
                          <span class="sb-copy-ic" aria-hidden="true">{{ copiedKey === `task-code-${index}` ? '✓' : '⧉' }}</span>
                          <span>{{ copiedKey === `task-code-${index}` ? '已复制' : '复制代码' }}</span>
                        </button>
                      </div>
                      <pre><code>{{ block.code }}</code></pre>
                    </div>
                  </template>
                </div>
                <div v-if="selectedTask.citations.length" class="task-detail-section">
                  <span class="eyebrow">GROUNDING</span>
                  <strong>引用证据</strong>
                  <ul>
                    <li v-for="citation in selectedTask.citations" :key="citation">{{ citation }}</li>
                  </ul>
                </div>
                <details class="execution-details">
                  <summary>执行步骤 · {{ selectedTask.steps.length }} 步</summary>
                  <ol class="agent-steps">
                    <li v-for="step in selectedTask.steps" :key="`${step.name}-${step.status}`">
                      <strong>{{ step.name }}</strong> · {{ step.status }} · {{ step.detail }}
                    </li>
                  </ol>
                </details>
              </article>

              <article v-else class="task-detail-card task-detail-empty" aria-live="polite">
                <span class="eyebrow">TASK DETAIL</span>
                <h3>{{ taskActionId ? "正在读取任务详情…" : "选择左侧任务查看详情" }}</h3>
                <p>当前共加载 {{ taskRecords.length }} 条历史排查记录。点击左侧任意卡片或「查看详情」，即可在此查看完整答案、引用证据与 Agent 执行轨迹。</p>
                <div class="task-record-actions">
                  <button
                    type="button"
                    class="rd-btn is-pri"
                    :disabled="Boolean(taskActionId) || !taskRecords.length"
                    @click="taskRecords.length && openTaskRecord(taskRecords[0].task_id)"
                  >
                    {{ taskActionId ? "读取中…" : "打开最新一条任务" }}
                  </button>
                </div>
              </article>
            </div>
          </section>

          <section v-else-if="activeView === 'settings'" class="settings-page" aria-label="认证、成员与审计设置">
            <div class="settings-hero">
              <div>
                <span class="eyebrow">ACCESS & AUDIT</span>
                <h3>认证与组织权限</h3>
                <p>这里展示当前身份、项目成员和能力边界。敏感 Token 不会在页面回显。</p>
              </div>
              <span class="status-pill">{{ healthDetails?.auth_enabled ? "正式认证" : "本地演示 actor" }}</span>
            </div>

            <div class="settings-grid">
              <article class="settings-card">
                <span class="eyebrow">IDENTITY</span>
                <h4>当前身份</h4>
                <dl class="settings-facts">
                  <div><dt>用户名</dt><dd>{{ authUsername || "未启用正式认证" }}</dd></div>
                  <div><dt>Actor</dt><dd>{{ selectedActorId }}</dd></div>
                  <div><dt>认证接口</dt><dd>{{ healthDetails?.auth_enabled ? "/api/auth/login + /api/auth/me" : "未启用" }}</dd></div>
                </dl>
                <p class="settings-note">当前正式认证已经支持 PBKDF2 密码哈希、签名 Bearer Token 和 `/api/auth/me`。Token 只保存在浏览器本地，不在此页展示。</p>
              </article>

              <article class="settings-card">
                <span class="eyebrow">PROJECT MEMBERS</span>
                <h4>{{ currentProject?.name ?? "未选择项目" }} · 成员与角色</h4>
                <div class="member-list">
                  <div v-for="member in currentProject?.members ?? []" :key="member.actor_id" class="member-row">
                    <div>
                      <strong>{{ member.actor_id }}</strong>
                      <small>{{ member.role }}</small>
                    </div>
                    <span class="member-action-count">{{ member.actions.length }} 项能力</span>
                  </div>
                </div>
              </article>

              <article class="settings-card settings-card-wide">
                <span class="eyebrow">CAPABILITY BOUNDARY</span>
                <h4>当前角色权限</h4>
                <div class="tool-tags settings-action-list">
                  <span v-for="action in currentMember?.actions ?? []" :key="action" class="tool-tag">{{ action }}</span>
                  <span v-if="!currentMember" class="field-help">当前 actor 不属于项目成员。</span>
                </div>
                <p class="settings-note">这些权限来自当前项目注册器的本地 capability boundary；viewer/editor 切换不会触发索引。正式组织级 RBAC 和成员持久化尚未替换这套边界。</p>
              </article>

              <article class="settings-card settings-card-wide audit-card">
                <span class="eyebrow">AUDIT LOG</span>
                <h4>审计日志状态</h4>
                <div class="audit-status-row">
                  <span class="status-pill">审批日志：后端记录</span>
                  <span class="status-pill">页面查询：待接入</span>
                </div>
                <p class="settings-note">知识笔记、代码变更和 Issue 写回仍要求预览与审批；当前日志只记录安全元数据，不记录答案正文。组织级成员、审核人和可筛选审计事件将在 PostgreSQL 持久化模型确定后接入。</p>
              </article>
            </div>
          </section>

          <div v-else-if="activeView !== 'tasks'" class="workspace-placeholder">
            <span class="eyebrow">NEXT BUILD</span>
            <h3>{{ activeViewMeta.label }}页面骨架已就位</h3>
            <p>{{ activeViewMeta.description }}会在后续阶段接入真实数据和操作。当前项目上下文、权限和索引状态仍保持可见。</p>

            <div class="placeholder-grid">
              <article>
                <span class="placeholder-icon">✓</span>
                <div>
                  <strong>当前项目上下文</strong>
                  <p>{{ currentProject?.name ?? "尚未连接项目" }}</p>
                </div>
              </article>
              <article>
                <span class="placeholder-icon">▤</span>
                <div>
                  <strong>索引状态</strong>
                  <p>{{ indexSummary || "正在读取索引状态" }}</p>
                </div>
              </article>
              <article v-if="activeView === 'retrieval'">
                <span class="placeholder-icon">⌕</span>
                <div>
                  <strong>当前测试问题</strong>
                  <p>{{ query || "输入问题后在工作台运行一次检索" }}</p>
                </div>
              </article>
              <article v-else-if="activeView === 'tasks'">
                <span class="placeholder-icon">◷</span>
                <div>
                  <strong>任务状态</strong>
                  <p>后端任务快照已支持持久化，历史列表和恢复操作待接入。</p>
                </div>
              </article>
              <article v-else-if="activeView === 'evaluation'">
                <span class="placeholder-icon">◒</span>
                <div>
                  <strong>评测状态</strong>
                  <p>离线评测报告已生成，指标趋势和失败案例筛选待接入。</p>
                </div>
              </article>
              <article v-else>
                <span class="placeholder-icon">→</span>
                <div>
                  <strong>下一步</strong>
                  <p>先返回工作台提交问题，查看自然语言答案和单列引用证据。</p>
                </div>
              </article>
            </div>
          </div>
        </div>

        <aside class="rd-insp" aria-label="当前项目上下文">
          <div class="context-card">
            <div class="context-card-heading">
              <div>
                <span class="eyebrow">CONTEXT</span>
                <h2>当前上下文</h2>
              </div>
              <span class="health-badge" :class="`health-${backendHealth}`">
                {{ backendHealth === "online" ? "在线" : backendHealth === "checking" ? "检查中" : "离线" }}
              </span>
            </div>
            <dl class="context-facts">
              <div>
                <dt>项目</dt>
                <dd>{{ currentProject?.name ?? "未选择" }}</dd>
              </div>
              <div>
                <dt>角色</dt>
                <dd>{{ currentMember?.role ?? selectedActorId }}</dd>
              </div>
              <div>
                <dt>索引</dt>
                <dd>{{ indexSummary || "尚未读取" }}</dd>
              </div>
              <div>
                <dt>权限</dt>
                <dd>{{ currentProject?.read_only ? "外部只读" : canIndex() ? "可管理索引" : "只读检索" }}</dd>
              </div>
            </dl>
          </div>

          <div class="context-card">
            <span class="eyebrow">GROUNDING</span>
            <h2>证据上下文</h2>
            <template v-if="answer">
              <strong class="context-stat">{{ evidenceView.length }}</strong>
              <p>条去重后的直接证据</p>
              <div class="context-source-list">
                <span v-for="evidence in evidenceView.slice(0, 4)" :key="evidence.citation">
                  {{ evidence.source_path }} · L{{ evidence.start_line }}-L{{ evidence.end_line }}
                </span>
              </div>
            </template>
            <p v-else>提交问题后，这里会显示来源文件、行号和答案引用范围。</p>
          </div>

          <div class="context-card context-safety-card">
            <span class="eyebrow">SAFE WRITEBACK</span>
            <h2>安全边界</h2>
            <p>知识笔记、代码变更和外部 Issue 都必须先预览，再由具备权限的角色审批。</p>
          </div>
        </aside>
        </div>
      </div>
    </div>
  </div>
</template>
