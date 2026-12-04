# EX-02: Cross-platform prompting — evaluating diverse techniques in AI-powered text summarization

## AIM
To evaluate and compare four prompting techniques—zero-shot, few-shot, chain-of-thought-guided, and role-based prompting—across ChatGPT, Google Gemini, Claude, and Microsoft Copilot for technical text summarization. Summaries are assessed for accuracy, coherence, simplicity, speed, and user experience.

## 1. INTRODUCTION
Large Language Models (LLMs) can turn technical material into shorter explanations. The instructions supplied to a model can influence the quality and style of its summary.

- **Zero-shot prompting:** Gives the model a task without examples.
- **Few-shot prompting:** Provides examples of the expected input-output style.
- **Chain-of-thought-guided prompting:** Asks the model to identify and check key information before presenting the final answer. Only the final summary is evaluated; private reasoning is not requested.
- **Role-based prompting:** Assigns a role and audience, such as a computer science educator writing for undergraduates.

The same source article, target length, and evaluation criteria are used for all tests.

## 2. EXPERIMENT SCENARIO
An educational platform wants short and reliable summaries of technical topics for undergraduate students. The content curation team selects the topic **“The Basics of Blockchain Technology.”** The objective is to identify which combination of AI platform and prompting technique produces a clear, accurate, student-friendly summary without adding unsupported information.

## 3. SOURCE ARTICLE

### The Basics of Blockchain Technology

Blockchain is a type of distributed digital ledger used to record information across a network of computers. Instead of storing records in one central database controlled by a single organization, a blockchain maintains copies of its ledger across multiple participating computers, often called nodes. These nodes follow a shared protocol to agree on which transactions should be added.

Information is commonly grouped into blocks. A block may contain a set of validated transactions, a timestamp, and a cryptographic reference to the previous block. This reference connects blocks in chronological order and makes the structure a chain. If someone changes information in an earlier block, its cryptographic reference changes as well. The alteration can therefore be detected when other participants compare the chain with their copies. This design makes unauthorized modification difficult, although it does not make every blockchain system completely immune to attacks or mistakes.

A key feature of blockchain is the use of consensus mechanisms. A consensus mechanism is a method through which network participants agree on the state of the ledger. Different blockchains use different approaches. Proof of Work, for example, requires participants called miners to perform computational work to propose blocks. Proof of Stake selects or assigns validators based partly on the cryptocurrency they commit to the system. These approaches have different security, performance, and energy characteristics.

Cryptography also plays an important role. Hash functions convert input data into fixed-length outputs, helping identify changes in data. Public-key cryptography enables users to control digital assets and authorize transactions using pairs of related keys. A user's private key must be protected because it can provide control over assets associated with that key.

Blockchain networks may be public, private, or permissioned. Public blockchains allow broad participation, while private or permissioned systems restrict participation or validation to approved entities. The choice depends on the purpose, governance requirements, privacy needs, and trust model of the application.

Cryptocurrencies are one well-known application of blockchain, but the technology can also support supply-chain tracking, digital identity systems, document verification, and shared record management. Smart contracts are programs stored and executed on a blockchain when specified conditions are met. They can automate processes, but errors in their code may create risks.

Blockchain also has limitations. Some networks process transactions more slowly than centralized systems, and certain consensus mechanisms consume significant energy. Transaction fees, privacy concerns, regulatory uncertainty, data-storage requirements, and the difficulty of correcting mistakes must also be considered. Storing sensitive personal information directly on a public blockchain may be inappropriate because records can be difficult to remove.

In summary, blockchain is a shared ledger that uses linked blocks, cryptography, and consensus mechanisms to coordinate records among multiple participants. Its usefulness depends on the problem being solved and the design of the network. It is not automatically the best solution for every database or information-sharing requirement.

## 4. ALGORITHM / PROCEDURE
1. Select the source article on blockchain technology.
2. Use the exact same source text and summarization requirements on every AI platform.
3. Prepare four prompts representing the four prompting techniques.
4. Run each prompt on ChatGPT, Google Gemini, Claude, and Microsoft Copilot, giving 16 test cases.
5. Keep the requested summary length and output format consistent.
6. Record each final summary, response time, model/version, and any errors.
7. Evaluate every summary using the same five criteria.
8. Calculate the average score for each prompting technique and platform.
9. Compare the results and identify the most suitable combination for undergraduate educational summaries.

## 5. PROMPTING TECHNIQUES
Replace [SOURCE ARTICLE] in each prompt with the complete source article above.

### A. Zero-shot prompt
“Summarize the following article about blockchain technology in approximately 120–150 words. Explain the main idea, how blocks are connected, the role of consensus and cryptography, common applications, and major limitations. Use simple English suitable for undergraduate students. Do not add facts that are not present in the article.

Article: [SOURCE ARTICLE]”

**Purpose:** Tests the model's ability to understand and summarize the article without examples.

### B. Few-shot prompt
“Follow the style of the example below when summarizing the article.

Example input: ‘Solar energy converts sunlight into electricity using solar cells. It is renewable and produces electricity without direct emissions during operation, but output depends on sunlight and installation conditions.’

Example summary: ‘Solar energy uses sunlight to generate electricity. It is renewable and has low direct operating emissions, although its output depends on sunlight and system conditions.’

Now summarize the blockchain article in approximately 120–150 words. Preserve the important technical ideas, use simple undergraduate-level English, and do not introduce information that is absent from the source.

Article: [SOURCE ARTICLE]”

**Purpose:** Tests whether an example helps the model follow a consistent writing style and level of detail.

### C. Chain-of-thought-guided prompt
“Read the article carefully. Identify its central idea, essential technical concepts, applications, and limitations. Check that the key points are consistent with the source and remove repetition. Do not provide private step-by-step reasoning. Output only a clear summary of approximately 120–150 words for undergraduate students. Do not add unsupported facts.

Article: [SOURCE ARTICLE]”

**Purpose:** Tests whether instructions to identify and verify key information improve the final summary.

### D. Role-based prompt
“Act as an experienced computer science educator preparing learning material for first-year undergraduate students. Summarize the following article about blockchain technology in approximately 120–150 words. Explain technical terms in simple language while retaining essential concepts. Include the basic working principle, consensus, cryptography, applications, and limitations. Maintain an accurate, friendly, educational tone. Use only information supported by the article.

Article: [SOURCE ARTICLE]”

**Purpose:** Tests whether assigning an educational role and a defined audience improves clarity and usefulness.

## 6. CROSS-PLATFORM TEST MATRIX
Run all four prompts on each platform using the same source article.

| Platform | Zero-shot | Few-shot | Guided reasoning | Role-based |
|---|---|---|---|---|
| ChatGPT | Test 1 | Test 2 | Test 3 | Test 4 |
| Google Gemini | Test 5 | Test 6 | Test 7 | Test 8 |
| Claude | Test 9 | Test 10 | Test 11 | Test 12 |
| Microsoft Copilot | Test 13 | Test 14 | Test 15 | Test 16 |

For a fair comparison, use the same article, target length, language, and evaluation criteria. Record the product/model version and test date because platforms may change over time. If a platform is unavailable, mark the test as not run rather than estimating its output.

## 7. EVALUATION CRITERIA
Rate each generated summary on a scale of **1 to 5**.

| Criterion | What is evaluated | Score 1 | Score 5 |
|---|---|---|---|
| Accuracy | Correct representation of the source | Major factual errors or unsupported claims | Faithful to all important source ideas |
| Coherence | Logical flow and readability | Disconnected or confusing | Clear, well-organized flow |
| Simplicity | Ease of understanding for undergraduates | Unnecessarily complex | Simple language and clear explanations |
| Speed | Time taken to produce the response | Very slow for this test setup | Very fast for this test setup |
| User experience | Usefulness, formatting, and readability | Difficult to use | Well-formatted and student-friendly |

For speed, record actual elapsed time in seconds. Convert it to a 1–5 score only after all runs, using the same thresholds for every platform.

### Suggested speed scale
| Response time | Speed score |
|---|---:|
| 0–5 seconds | 5 |
| 6–10 seconds | 4 |
| 11–20 seconds | 3 |
| 21–30 seconds | 2 |
| More than 30 seconds | 1 |

Response times depend on internet connection, platform load, model selection, and account limits. Record observed times rather than treating these thresholds as universal performance standards.

### Overall score
**Overall Score = (Accuracy + Coherence + Simplicity + Speed + User Experience) / 5**

The maximum overall score is 5. Calculate the average of the four test cases for each platform and the average of the four platform results for each prompting technique.

## 8. OBSERVATION TABLE
Enter scores after running the prompts. Each row represents one platform-technique combination.

| Platform | Prompting technique | Accuracy / 5 | Coherence / 5 | Simplicity / 5 | Speed / 5 | User experience / 5 | Overall / 5 |
|---|---|---:|---:|---:|---:|---:|---:|
| ChatGPT | Zero-shot | — | — | — | — | — | — |
| ChatGPT | Few-shot | — | — | — | — | — | — |
| ChatGPT | Guided reasoning | — | — | — | — | — | — |
| ChatGPT | Role-based | — | — | — | — | — | — |
| Gemini | Zero-shot | — | — | — | — | — | — |
| Gemini | Few-shot | — | — | — | — | — | — |
| Gemini | Guided reasoning | — | — | — | — | — | — |
| Gemini | Role-based | — | — | — | — | — | — |
| Claude | Zero-shot | — | — | — | — | — | — |
| Claude | Few-shot | — | — | — | — | — | — |
| Claude | Guided reasoning | — | — | — | — | — | — |
| Claude | Role-based | — | — | — | — | — | — |
| Copilot | Zero-shot | — | — | — | — | — | — |
| Copilot | Few-shot | — | — | — | — | — | — |
| Copilot | Guided reasoning | — | — | — | — | — | — |
| Copilot | Role-based | — | — | — | — | — | — |

## 9. SAMPLE SUMMARY (REFERENCE OUTPUT)

### Blockchain Technology — Simple Summary

Blockchain is a shared digital ledger that stores information across a network of computers instead of relying on one central database. Data is grouped into blocks, and each block contains a cryptographic reference to the previous block, creating a connected chain. Consensus mechanisms help network participants agree on which records should be added. Cryptography helps protect transactions and reveal unauthorized changes. Blockchain can support cryptocurrencies, supply-chain tracking, digital identity, document verification, and smart contracts. However, it also has limitations, including transaction delays, energy consumption in some networks, fees, privacy concerns, and regulatory uncertainty. Public, private, and permissioned blockchains offer different levels of participation and control. Blockchain is useful when multiple participants need to maintain shared records, but it is not necessarily the best choice for every data-storage problem.

This is a reference summary prepared for the experiment. It is not represented as an output generated by any of the four platforms.

## 10. RESULT AND DISCUSSION
The experiment compares 16 combinations of AI platform and prompting technique. The final result must be determined from the recorded outputs and scores in the observation table.

The following points should guide the discussion:
- **Zero-shot prompting** provides a baseline and requires the least prompt preparation.
- **Few-shot prompting** may improve consistency because the model receives an example of the expected style.
- **Chain-of-thought-guided prompting** can encourage systematic coverage of key information; evaluate the final answer for accuracy rather than requesting hidden reasoning.
- **Role-based prompting** defines the audience and tone, which can be useful for educational content.
- Platform performance may differ according to model, version, context limits, and response settings.

Do not declare a platform the winner based only on writing style. Accuracy and coverage of the source are essential for educational summaries. The best combination is the one with the strongest overall score while maintaining factual correctness.

## 11. CONCLUSION
This experiment establishes a consistent method for evaluating zero-shot, few-shot, chain-of-thought-guided, and role-based prompting across ChatGPT, Google Gemini, Claude, and Microsoft Copilot. It demonstrates how prompt design can influence the accuracy, coherence, simplicity, speed, and usability of AI-generated summaries. The observation and scoring tables allow the results to be compared fairly. The most effective platform and prompting technique should be selected using actual recorded test results, with factual accuracy given particular importance.

## 12. PRECAUTIONS
1. Use the same source article for every test.
2. Keep target summary length and output requirements consistent.
3. Do not include personal opinions or outside facts in generated summaries.
4. Record the model/version and date of each test.
5. Measure response time using the same method for all platforms.
6. Evaluate summaries against the source article, not only against each other.
7. Do not report unperformed tests or estimated scores as actual observations.
