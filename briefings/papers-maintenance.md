# 调研与维护计划

每天约 07:00（Asia/Shanghai，含周末）同时检索「核心方向」与「启发方向」的新预印本、录用与正式发表，核对后写入论文清单，并同步更新 `/workspace/briefings/papers/papers.json`、`/workspace/briefings/papers/latest.md` 与 `digest-YYYY-MM-DD.md`。回溯补录不写入当日早报新增。每周六上午另跟踪尚未正式发表/会议录用条目的状态变化（录用、修订、撤稿、新版本），只在 latest.md 和当天 digest 末尾追加「状态跟踪」一节，不覆盖当天已有的新论文要点。早报由总管约 08:00 汇总发送；清单只维护论文数据，不直接对用户发完整早报。网页从 `papers.json` 重新生成。

## 核心方向

视觉到代码、截图/UI 到代码、图表到代码、图示/UML 到代码、视频到代码、代码到视觉、视觉软件修复、会写代码的 GUI/computer-use agent。不扩成普通纯文本 LLM coding。多模态代码智能是主线。

## 启发方向

智能体（agents：多智能体协作、agentic memory、computer-use/Web agent 评测与基础模型等）、世界模型（world models：视频/潜空间世界基础模型、代码世界模型、GUI 转移验证及其综述）、具身智能（embodied intelligence：VLA/机器人基础模型中可迁移的感知–规划–动作结构）。「等」暂不单列新方向；仿真/数字孪生并入世界模型讨论。收录标准：不是该领域全量论文，只收对多模态代码智能有可说明启发的代表工作；备注写启发，并区分作者结论、合理推断、待验证假设。每天（含周末）调研同时覆盖核心与启发；周六未发表状态跟踪仍只在 latest.md 与当天 digest 末尾追加「状态跟踪」一节。

## AI 评分

每次调研向清单新增论文（含回溯补录）时，同时为新条目打 AI 评分，写入 `/workspace/briefings/site-refactor/papers-extras.json` 的 `scores`，键为论文 `id`。分数为 0 到 100 的整数：按同一口径独立打两次，写入两次平均后向下取整的结果。评分口径见 `/workspace/briefings/papers/_research/scoring-rubric.md`；分数反映论文对多模态代码智能及其启发方向的研究价值，而不是新闻热度。不要改 `papers.json` 的既有字段，不要填占位分数，不要为凑分布改分，不要部署网页。

## 代码仓

以后新增论文（含回溯补录）时，打开论文正文、项目页并上网搜索，核实该论文自己的开源仓库；不要只看摘要。GitHub 和 Hugging Face 分开记录，两者都有就都记。Hugging Face 只记该论文自己发布的模型、数据集或 Space，不记论文引用的别人的页面。写入 /workspace/briefings/site-refactor/papers-extras.json 的 code_repos，值为对象，例如 {"github":"https://github.com/...","huggingface":"https://huggingface.co/..."}，没有的字段省略，不写成纯字符串。只写核实过的链接；只放了占位、明确写尚未发布代码的仓库不算已开源；Awesome 列表不当作代码仓。无法确认的不写入。不改 papers.json，不部署网页。
