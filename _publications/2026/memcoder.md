---
title:          "Learning from Execution: Self-Evolving Memory for Private-Library Code Generation"
date:           2026-04-27
selected:       False
pub:            "The 49th International Conference on Software Engineering (ICSE 2027)"
# pub_pre:        "Submitted to ACL 2026"
# pub_post:       'Under review.'
# pub_last:       ' <span class="badge badge-pill badge-publication badge-success">Spotlight</span>'
pub_date:       "Apr 2026"
semantic_scholar_id: 5d2273e9c5fce415e492ab37efc7f02478657911  # use this to retrieve citation count
abstract: >-
  Large Language Models (LLMs) perform well on general code generation but struggle in enterprise settings that rely on private libraries absent from public pre-training corpora. Existing Retrieval-Augmented Generation (RAG) methods provide static API documentation, helping models identify what APIs to use but not ensuring how to use them correctly. Even with oracle API-document retrieval, our analysis reveals recurring API misuse, flawed API composition, and incorrect task-solving strategies. To address this limitation, we propose MEMCoder, a training-free self-evolving memory framework that converts execution feedback into reusable Usage Guidelines. MEMCoder augments existing RAG pipelines with API-level, cross-API-level, and task-level memories that capture successful code examples and lessons from failures. During generation, it retrieves relevant memories alongside static documentation; after execution, it reflects on feedback to create and update memories for subsequent tasks. We evaluate MEMCoder across seven LLMs and five benchmarks, including three API-renamed adaptations that simulate unfamiliar library interfaces. The experiments cover three RAG backbones, Python and C++, and settings with and without mini-SWE-agent. Across all evaluated configurations, MEMCoder improves pass@1 over the corresponding RAG baselines by 22.90 percentage points on average and outperforms adapted self-evolving memory methods.
cover:          /assets/images/covers/memcoder.png
authors:
  - Mofei Li*
  - Taozhi Chen*
  - Guowei Yang
  - Jia Li
links:
  Paper: https://arxiv.org/pdf/2604.24222
  Code: https://github.com/THU-Agent/MEMCoder
---
