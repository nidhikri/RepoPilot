# Gemini -> Gemini migration

This project uses Spring AI Google GenAI instead of Spring AI Gemini.

Changes:
- Removed `spring-ai-starter-model-gemini`.
- Added `spring-ai-starter-model-google-genai` for chat.
- Added `spring-ai-starter-model-google-genai-embedding` for embeddings.
- Configured `GEMINI_API_KEY` as the single secret for both services.
- Default chat model: `gemini-2.5-flash`.
- Default embedding model: `text-embedding-001`.
- Configured pgvector for 768 dimensions to match `text-embedding-001`.
- Java target set to 17.
- Added `application.properties` and environment templates.

No Gemini key is required.
