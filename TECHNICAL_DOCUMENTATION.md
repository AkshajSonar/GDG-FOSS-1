# Tech Deep Dive: Retrieval Augmented Generation (RAG)
**Written by:** Ganga Kaur / LCI2025033

---

## The Hook: Why I Chose This Stack
Recently, I participated in RAGathon which was a Machine Learning Competition conducted by our seniors, so being familiar with RAG and deeply interested towards it, I chose to dive deeper into it.
<br>
**Problem:** I am deeply moved by the issue of large documents like the Insurance policies that are really crucial and contain important information but these documents are really hard to read and comprehend. These documents seem complex to large number of people so I chose this stack to provide solution to this problem.
<br>
**Solution:** To solve this problem, an AI chatbot is created that helps users understand complex legal jargon and hidden clauses in insurance or policy documents.

## Under the Hood: How it Works
**Ingestion:** The AI bot ingests a set of 3–5 official documents (e.g. We were given Titan secure Health Insurance Policy). These documents are basically broken down into smaller chunks.
<br>
**Embedding:** These chunks are converted into numerical vectors. Also, the user's prompt is also converted into vectors (query embedding).
<br>
**Storage:** The numerical vectors are then stored in a vector database (for eg. I used chromaDB)
<br>
**Retrieval:** When a user asks a question, the system finds the most most semantically similar chunks and feed it to the LLM as context to generate a precise answer.

## The Trade-offs: Pros and Cons
## PROS
* The AI chatbot enables the user to ask for clarifications based on coverage, penalties, or exclusions (e.g. Does this policy cover injuries from extreme sports? or What is the penalty for early cancellation?).
* The bot also explicitly cites the Section and Clause number for every answer it provided to ensure transparency and trust.
* This RAG model is really accurate and gets easily updated with new data without retraining a model(speciality of RAG).
## CONS
* Sometimes the system takes out wrong chunks from the database and thus gives completely wrong answer to the user's prompt.
* RAG is kind of slow (introduces latency) because it has to perform numerous tasks like searching for the most semantically similar chunks and then giving it to the LLM which takes time.

## From Theory to Practice: Overcoming Roadblocks
* One of the challenges that I faced was that if the AI didn't have answer to the user's prompt, instead of being honest, it would go about doing guess work which is a huge no when we are dealing with serious documents like Insurance Policies. So I made the chatbot in a way that if it doesn't know answer to any question, it would simply say 'I don't know'.
* Initially, the response time of the chatbot was too long i.e. the chatbot took ages to provide answer to the user's prompt, but eventually I fixed it by optimizing my code and the retrieval pipeline.
* Downloading requirements.txt through the command 'pip install -r requirements.txt' became a never ending task for me because of the constant network issue and storage issue in my PC but eventually I managed to fix it and continue with the project successfully.

