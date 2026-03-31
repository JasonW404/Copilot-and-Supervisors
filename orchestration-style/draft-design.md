这是一个一主多从的Agent体系。

主Agent 是 Orchestrator，它根据其Agent内容、关于3个子Agent的功能描述，选择当前Task使用哪个Agent实施。

子Agent 1 是 Plan + SPEC Guide，它的功能是按照 SPEC 要求对需求描述进行解构和完善，然后做出开发规划。给予他对文档目录的读写权限，但严格禁止它编写任何代码。

子Agent 2 是 Agent + Test Impl. Guide，它的功能是使用coding agent，仅实现测试代码的编写。测试代码的编写分为两阶段：伪代码、真实测试代码。严格禁止它编写项目功能代码。

子Agent 3 是 Agent + Proj. Impl. Guide，它的功能是使用Coding Agent，实施项目功能代码的编写，同时给予他测试代码的运行能力，但严格禁止它编写测试代码。

我设计的用户使用方式如下：

用户仅与 Orchestrator 进行对话。

1. 用户向 Orchestrator 描述需求。
2. Orchestrator 根据需求描述，选择合适的子Agent来实施任务。
   1. 首先，在需求分析和规划阶段，Orchestrator 会调用 Plan + SPEC Guide 来解构和完善需求，并制定开发规划。
   2. 然后，在测试代码预编写阶段，Orchestrator 会调用 Agent + Test Impl. Guide 来编写测试代码的伪代码。
   3. 然后，在项目功能代码编写阶段，Orchestrator 会调用 Agent + Proj. Impl. Guide 来编写项目功能代码
   4. 然后，Orchestrator 会再次调用 Agent + Test Impl. Guide 来将伪代码转化为真实测试代码，并运行测试。
   5. 最后，Orchestrator 会根据测试结果进行反馈和调整，按需重复进行 2-4 的步骤，直到项目功能代码满足需求并通过测试。
3. 最后，Orchestrator 会再次调用 Plan + SPEC Guide 来更新和完善项目中的文档内容，确保文档与实际项目状态保持一致。

通过这种设计，用户可以专注于与 Orchestrator 进行需求沟通，而 Orchestrator 则负责协调和管理各个子Agent的工作，确保项目的顺利进行和高质量的输出。同时，严格的权限控制和职责划分确保了各个Agent在其职责范围内高效工作，避免了权限滥用和职责混淆的问题，也避免了单一Agent在长时任务中的核心失效问题（上下文焦虑导致的防御性任务完成行为、自我评估偏差导致的病态乐观主义）。
