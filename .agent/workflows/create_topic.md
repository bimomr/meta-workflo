---
description: Create a new Topic in the Agent OS system
---

1.  **Read the Topic Index**
    - Read `agent-workspace/Topic/index.md` to see the current list of topics.
    - Identify the last `TOPIC_NNN` ID used.
    - Determine the next ID (e.g., if `TOPIC_002` exists, next is `TOPIC_003`).

2.  **Get Topic Details**
    - If the user hasn't provided a **Title**, ask for it.
    - If the user hasn't provided a **Description**, ask for it (or draft one based on context).

3.  **Create Topic File**
    - Create a new file at `agent-workspace/Topic/TOPIC_{NNN}.md`.
    - Use the following template:
      ```markdown
      # {Title}

      **ID:** TOPIC_{NNN} | **Status:** 💬 Aktif | **Prioritas:** 🟡 Normal
      **Dibuat:** {Current Date YYYY-MM-DD} | **Update:** {Current Date YYYY-MM-DD}

      ## Deskripsi
      {Description}

      ## Poin Penting
      - 

      ## Terkait
      Find: - | Plan: -
      ```

4.  **Update Topic Index**
    - Edit `agent-workspace/Topic/index.md`.
    - Add a new row to the `## 💬 Aktif` table:
      `| TOPIC_{NNN} | {Title} | 🟡 Normal |`
    - Update the **Ringkasan** line to reflect the new count (increment the 💬 value).

5.  **Log Activity**
    - Append a line to `agent-workspace/Log/aktivitas.md`.
    - Format: `| {Time HH:mm} | Buat Topic | TOPIC_{NNN} | {Title} |`

6.  **Confirm & Transition**
    - Inform the user that the topic has been created.
    - Explicitly state that you are now entering the **Discussion Cycle**.

7.  **Auto-Start Discussion**
    - Immediately execute the workflow `.agent/workflows/discussion_cycle.md`.
    - Use the newly created `TOPIC_{NNN}` as the target context.
