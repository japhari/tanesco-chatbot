# TANESCO Chatbot Data

This folder contains starter knowledge data for a TANESCO customer-service chatbot.

Files:

- `data/tanesco_chatbot_knowledge.jsonl` - retrieval records in JSON Lines format.
- `data/tanesco_finetune_chat.jsonl` - the same verified answers reshaped into chat-format fine-tuning examples (`{"messages": [system, user, assistant]}`), with each answer paired against its original intent examples plus additional natural paraphrases of the same question. No new facts were introduced beyond what's in `tanesco_chatbot_knowledge.jsonl` - only more ways a customer might phrase the same verified question. 206 examples across 36 source records.
- `data/tanesco_sources.json` - official source URLs and live API/document endpoints used.
- `data/answer_policy.md` - rules for how the chatbot should answer safely.

Recommended use:

1. Load the JSONL records into your vector database or chatbot knowledge base.
2. Use `tanesco_finetune_chat.jsonl` directly as a training file for chat-format fine-tuning (e.g. OpenAI/Anthropic-style `messages` JSONL).
3. Keep source URLs in metadata so answers can cite or link to official TANESCO pages.
4. For tariffs, tenders, outages, and announcements, refresh from the live TANESCO website/API instead of relying on old embedded answers.
5. Support both English and Swahili user questions. The records include common Swahili wording where helpful.

Verified public source: `https://www.tanesco.co.tz/`.
