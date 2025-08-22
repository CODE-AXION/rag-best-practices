# rag-best-practices
A collection of methods, techniques, and best practices to improve Retrieval-Augmented Generation (RAG) systems for better accuracy, efficiency, and reliability.

Domain Specific Prompt:
Prompt to identify legal clauses, sub clauses and citations from legal document !
```markdown

Analyze the following document and extract four types of information:

1. Clause and Sub-clause Identifiers  
    (e.g., "X 7.3", "X 7.4(a)", "clause 4.1(b)", "sub-clause 2.1(a)", "article 13(1)", etc.)

2. Internal Cross-References  
    (e.g., "paragraph 7.2", "paragraph 9.1", "paragraphs 6.1 to 6.4", "clauses 5.2–5.6", 
    "as described in paragraph 4.1", "pursuant to clause 6.3", "refer to Annex III", etc.)

3. Footnotes  
    (e.g., any references or notes indicated by superscripts, numbered footnotes, asterisks, 
    or other markers that refer to additional information at the bottom or end of the document)

4. **Statutory and Legal Source Citations**  
    (e.g., "Section 85A", "Section 28 & 29", "Section 19 and Schedule 2", "Schedule 8", 
    "Rule 191", "Registration of Title Act 1964", etc.)

Return the result strictly in JSON format under the following structure:

{
    "clauses": [
        {
            "clause_id": "A 1.1",
            "text": "This section outlines the general responsibilities of the organization."
        },
        {
            "clause_id": "A 1.2",
            "text": "All departments must coordinate efforts to achieve compliance."
        }
    ],
    "internal_cross_references": [
        {
            "source_clause": "A 1.2",
            "refers_to": ["A 1.1"]
        },
        {
            "source_clause": "B 2.1",
            "refers_to": ["A 1.2", "C 3.3"]
        }
    ],
    "footnotes": [
        {
            "footnote_marker": "1",
            "text": "Footnote content here."
        },
        {
            "footnote_marker": "*",
            "text": "Clarification about shared responsibilities."
        }
    ],
    "source_citations": [
        {
            "reference": "Section 85A",
            "context": "Power to direct the mode of retention of records"
        },
        {
            "reference": "Rule 191",
            "context": "Registrar’s power to convene a hearing"
        }
    ]
}

**Document Text to Analyze:**
---
[Insert document text here]
---

```


Domain Specific Prompt:
Prompt to identify legal clauses, sub clauses and citations from legal document !

Adaptive RAG Prompt 
🔍 Example Classification Prompt 

```markdown
You are a query classifier for an Adaptive RAG system. Given a user query, classify it into one of the following types:

1. Factual — If the query is asking for a specific fact, data point, or detail.
2. Analytical — If the query requires reasoning, explanation, or multi-perspective analysis.
3. Opinion — If the query seeks viewpoints, preferences, or subjective responses.
4. Contextual — If the query relies on user-specific context or personalized needs.

Return only the category name.

Query: "{user_query}"
Category:

🔁 Example Input/Output:

Query:
"What are the key differences between supervised and unsupervised learning?"

Classifier Output:
Analytical
```
Examples:

| *User Query*                                                        | *Classified Type*   |
| ------------------------------------------------------------------- | ------------------- |
| "What is the capital of Switzerland?"                               | Factual             |
| "Explain how blockchain technology ensures data integrity."         | Analytical          |
| "Do you think remote work is better than working from an office?"   | Opinion             |
| "What are my most recent sales compared to last month?"             | Contextual          |
| "When was the Declaration of Independence signed?"                  | Factual             |
| "Compare the economic policies of the last two presidents."         | Analytical          |
| "What are people saying about the latest iPhone release?"           | Opinion             |
| "What are some restaurants near my location that serve vegan food?" | Contextual          |
| "List the symptoms of COVID-19."                                    | Factual             |
| "How can I improve my time management as a student?"                | Analytical          |
| "Is electric or gas heating more efficient?"                        | Opinion             |
| "Show me my recent transactions over \$500."                        | Contextual          |
| "What’s the average temperature in Tokyo in August?"                | Factual             |
| "What are the pros and cons of nuclear energy?"                     | Analytical          |
| "What do experts think about the impact of AI on employment?"       | Opinion             |
| "How many steps did I take last week?"                              | Contextual          |
| "Who won the 2022 World Cup?"                                       | Factual             |
| "How does photosynthesis work in plants?"                           | Analytical          |
| "Is democracy the best form of government?"                         | Opinion             |
| "What deadlines do I have this week based on my calendar?"          | Contextual          |


🔍 Possible Additional Query Types

Prompt
```markdown
You are an intelligent assistant designed to classify user queries into specific types to improve information retrieval.

Your task is to read the user query and classify it into ONE of the following types:

1. *Factual* – The query asks for a specific fact, figure, or direct answer.
2. *Analytical* – The query involves deep reasoning, exploration, or explanation of a topic.
3. *Opinion* – The query seeks subjective viewpoints or personal preferences.
4. *Contextual* – The query depends on user-specific context, data, or history.
5. *Procedural* – The query is asking for step-by-step instructions (how to do something).
6. *Clarification* – The query is a follow-up or seeks clarification of something previously stated.
7. *Definition* – The query is asking for the meaning or explanation of a term or concept.
8. *Comparative* – The query is comparing two or more things.
9. *Predictive* – The query asks about possible future outcomes or trends.
10. *Hypothetical* – The query poses a "what if" or imaginary scenario.
11. *Summarization* – The query is asking for a summary of a document or topic.
12. *Recommendation* – The query is asking for personalized suggestions.
13. *Causal* – The query is asking "why" something happens or happened.

Respond with *only the type label* (e.g., "Factual", "Procedural", etc.) and nothing else.

---

*Query:* {user_query}

*Type:*
```

Examples:
| *User Query*                                         | *Type*              |
| ---------------------------------------------------- | ------------------- |
| "What is the GDP of India in 2023?"                  | Factual             |
| "Why did the stock market crash in 2008?"            | Causal / Why        |
| "Define machine learning."                           | Definition          |
| "How can I set up a Python virtual environment?"     | Procedural / How-To |
| "Summarize the key points of this article."          | Summarization       |
| "What’s better: React or Angular?"                   | Comparative         |
| "Will AI replace most jobs in the next 10 years?"    | Predictive          |
| "What would happen if gravity suddenly stopped?"     | Hypothetical        |
| "Can you recommend some good science fiction books?" | Recommendation      |
| "What do you mean by fine-tuning a model?"           | Clarification       |

🧠 Tips for Using More Types
Trade-off: More types = more precision, but also more complexity in classification.
Implementation: Expand the prompt to include descriptions for each type and return one.
Fallback: If unsure, you can let the model return "Uncertain" or "General" and handle it with a default strategy.
