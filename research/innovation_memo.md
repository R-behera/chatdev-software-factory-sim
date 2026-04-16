# Innovation memo: ChatDev Software Factory Sim

        ## Research anchor

        - Paper: ChatDev: Communicative Agents for Software Development
        - Score: 9.73/10
        - Official repo: https://github.com/OpenBMB/ChatDev

        ## What this project does differently

        - Wrap the upstream software agents capability in a reviewable operator workflow instead of a single demo script.
- Surface latency, quality, and execution traces so the system feels deployment-ready rather than experimental.
- Design a distinct UI and reporting layer that makes the project portfolio-friendly and easier to explain.

        ## What the upstream code showed

        - Mixed filename conventions detected: PascalCase, camelCase, kebab-case, snake_case.
- Open maintenance markers detected: TODO in 2 file(s).
- Large files that may benefit from decomposition: frontend/package-lock.json (3017 lines), runtime/node/executor/agent_executor.py (1336 lines), functions/function_calling/file.py (1100 lines).

        ## Why the difference matters

        - It makes the original idea easier to explain to operators, hiring managers, and stakeholders.
        - It moves the work from a research or notebook framing into a product and deployment framing.
        - It produces stronger portfolio evidence because the system includes UI, docs, API behavior, screenshots, and clear business outcomes.

        ## Easier production path

        - Keep the first version lightweight and easy to run locally.
        - Preserve a visible API surface, health endpoint, and operator workflow.
        - Package evaluation, screenshots, and runbooks alongside the model or LLM logic.
