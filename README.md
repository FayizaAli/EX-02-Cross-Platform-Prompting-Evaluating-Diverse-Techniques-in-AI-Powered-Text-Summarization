# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization
# Name:Fayiza M
# Reg No:212225040088
## AIM
To evaluate and compare the effectiveness of prompting techniques (zero-shot, few-shot, chain-of-thought, role-based) across different AI platforms (e.g., ChatGPT, Gemini, Claude, Copilot) in a specific task: text summarization.

## Scenario:
You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. Your task is to summarize a 500-word technical article on "The Basics of Blockchain Technology" using multiple AI platforms and prompting strategies.

Your goal is to determine which combination of prompting technique + platform provides the best summary in terms of:

Accuracy

Coherence

Simplicity

Speed

User experience

## Output
### Article: The Basics of Blockchain Technology 

Understanding Blockchain Technology Blockchain is a distributed digital ledger technology that enables information to be stored securely, transparently, and permanently across a network of computers. Unlike traditional databases, which are typically managed by a central authority, blockchain operates through a decentralized network where multiple participants maintain copies of the same data. 

A blockchain consists of a series of blocks connected in chronological order. Each block contains three important components: data, a cryptographic hash, and the hash of the previous block. The data stored in a block depends on the type of blockchain. For example, in a cryptocurrency blockchain, the data may include transaction details such as the sender, receiver, and amount transferred. 

A cryptographic hash is a unique digital fingerprint generated from the information inside a block. Even a small change in the block's data produces a completely different hash. Each block also stores the hash of the previous block, creating a chain of interconnected blocks. This structure makes unauthorized modifications easy to detect because changing an earlier block would require updating the subsequent blocks as well. 

Blockchain uses consensus mechanisms to ensure that all participants in the network agree on the validity of transactions. Two common consensus mechanisms are Proof of Work (PoW) and Proof of Stake (PoS). Proof of Work requires participants, known as miners, to solve computationally difficult mathematical problems to validate transactions and add new blocks. Proof of Stake selects validators based on the amount of cryptocurrency they commit or stake in the network. PoS generally consumes less energy than PoW. 

Another important feature of blockchain technology is decentralization. Since the ledger is distributed across multiple computers, there is no single central authority controlling the entire system. This reduces dependence on intermediaries and improves transparency. Participants can independently verify transactions recorded on the blockchain. 

Blockchain technology has several practical applications beyond cryptocurrencies. In supply chain management, it can track products from manufacturers to customers, improving transparency and traceability. In healthcare, blockchain can help maintain secure medical records and control access to sensitive information. In banking, it can support faster cross-border transactions and reduce the need for intermediaries. Smart contracts are another application. These are self-executing programs stored on a blockchain that automatically perform predefined actions when specified conditions are met. 

Despite its advantages, blockchain has certain limitations. Some blockchain networks have scalability issues and may process transactions more slowly than traditional payment systems. Proof of Work networks can consume significant amounts of electricity. Implementing blockchain infrastructure can also be expensive and technically complex. Additionally, once information is recorded on a blockchain, correcting inaccurate information can be difficult. 

In conclusion, blockchain is an innovative technology that provides decentralized, transparent, and tamper-evident data management. Although challenges such as scalability, energy consumption, and implementation costs remain, blockchain continues to offer opportunities across industries including finance, healthcare, supply chain management, and digital identity management. 

### BASIC PROMPT 

 Summarize the following article about Blockchain Technology.  

[ARTICLE] 

 Model output:  

Blockchain is a decentralized, distributed digital ledger that records data securely and transparently across multiple computers rather than relying on a single central authority. 

 

Core Structure and Mechanics 

Linked Blocks: Data is stored in chronological blocks. Each block holds payload data (such as cryptocurrency transfer details), a unique cryptographic hash, and the hash of the prior block. 

Tamper Evidence: Because every block links to the previous hash, altering an earlier block requires updating all later blocks, making unauthorized changes easy to spot. 

Decentralization: Multiple network participants hold identical ledger copies, reducing reliance on intermediaries and allowing independent verification. 

Consensus Mechanisms: Participants validate transactions through shared rules. Proof of Work (PoW) uses miners solving hard math problems, while Proof of Stake (PoS) selects validators based on staked cryptocurrency and generally uses less energy. 

Key Applications and Limitations 

Aspect 

Summary 

Use Cases 

Supply chain tracking, controlled medical records, faster cross-border banking, digital identity management, and smart contracts (self-executing programs triggered when conditions are met). 

Limitations 

Scalability bottlenecks and slower transaction speeds than traditional payment networks, high electricity use in PoW systems, high technical complexity and setup costs, and difficulty fixing errors once recorded. 

 

### ROLE-BASED PROMPT:     

Act as an experienced computer science professor who specializes in blockchain technology. Summarize the following article, "The Basics of Blockchain Technology," for undergraduate computer science students. Explain the important concepts in simple language while maintaining technical accuracy. Focus on the fundamental working principles, important features, applications, and limitations of blockchain. Avoid unnecessary technical jargon and ensure that the summary is easy for beginners to understand. 

Article:  

[ARTICLE] 

MODEL OUTPUT:  

Think of a blockchain as a shared, append-only digital ledger replicated across a peer-to-peer network rather than stored on a single central server. Instead of trusting one database administrator to maintain the truth, every participating computer holds a synchronized copy of the data and mathematically verifies every update. 

1. How a Blockchain Works (Fundamental Principles) 

At the data-structure level, a blockchain operates much like a tamper-evident linked list where pointers are replaced by cryptographic hashes: 

Anatomy of a Block: Data is grouped into chronological blocks. Each block stores three core elements: 

Payload Data: The actual records (e.g., transaction sender, receiver, and transfer amount). 

Cryptographic Hash: A fixed-length, unique digital fingerprint computed from the block's contents. Even changing a single bit inside the block produces a completely unrecognizable hash. 

Previous Block's Hash: A reference linking the current block directly to the block created immediately before it. 

Immutability & Tamper Evidence: Because each block embeds the hash of its predecessor, modifying an old record breaks the hash link for that block and every subsequent block in the chain. Any node on the network can instantly detect the discrepancy and reject the altered copy. 

Consensus Mechanisms: Without a central server, nodes need a protocol to agree on which new blocks are valid: 

Proof of Work (PoW): Participants (miners) compete to solve computationally expensive mathematical puzzles to validate transactions and append the next block. 

Proof of Stake (PoS): Participants (validators) are chosen to propose and verify blocks based on the amount of cryptocurrency they lock up (stake) as collateral, requiring significantly less electrical energy than PoW. 

 

2. Core Architectural Features 

Decentralization: Control and storage are distributed across many independent nodes, eliminating single points of failure and reducing reliance on third-party intermediaries. 

Transparency & Auditability: Any network participant can inspect the ledger and independently verify the validity of recorded transactions. 

 

3. Real-World Applications Beyond Cryptocurrency 

Domain 

Practical Use Case 

Smart Contracts 

Self-executing programs stored directly on the chain that automatically enforce rules and trigger actions once predefined conditions are met. 

Supply Chain 

End-to-end tracking of goods from manufacturer to consumer to verify origin and authenticity. 

Healthcare 

Securing patient medical records while giving authorized providers controlled, auditable access. 

Banking & Identity 

Streamlining cross-border settlements without middlemen and managing verifiable digital identities. 

 

4. Engineering Trade-offs and Limitations 

Every architectural choice in computer science comes with trade-offs, and blockchain is no exception: 

Scalability & Throughput: Requiring network-wide agreement slows down transaction processing compared to centralized payment networks. 

Energy Overhead: Computational validation in PoW systems demands substantial electricity. 

Cost & Complexity: Deploying, integrating, and maintaining decentralized infrastructure is technically demanding and expensive. 

Rigidity of Data: Because the ledger is designed to be permanent, correcting human errors or inaccurate entries after they are committed is notoriously difficult. 

 
### CONTEXT-BASED PROMPT     

You are preparing educational content for an online learning platform that provides short research and technology summaries to undergraduate students. The students are beginners in blockchain technology. They need to understand the fundamental concepts without reading the entire technical article. Summarize the following article about Blockchain Technology. Prioritize the working mechanism of blockchain, cryptographic hashing, consensus mechanisms, decentralization, real-world applications, and limitations. Make the summary informative and educational so that students can understand the topic and use it for examination preparation. 

Article:  

[ARTICLE] 

MODEL OUTPUT: 

Blockchain is a distributed digital ledger that stores data permanently, transparently, and securely across a peer-to-peer network of computers, eliminating the need for a central authority. 

1. Working Mechanism & Block Structure 

A blockchain organizes records into sequential, chronologically linked containers called blocks. Every block consists of three fundamental components: 

Data: The stored records, which vary by network type (e.g., sender, receiver, and transfer amount in a cryptocurrency network). 

Cryptographic Hash: A unique digital fingerprint generated mathematically from the block's contents. 

Previous Block's Hash: A reference pointer linking the block to the one immediately preceding it. 

 

2. Cryptographic Hashing & Tamper Evidence 

Avalanche Sensitivity: Any modification to a block's data—no matter how minor—produces a completely different cryptographic hash. 

Chain Integrity: Because each block records the previous block's hash, altering an earlier block invalidates its hash and breaks the link to every subsequent block. To hide tampering, an attacker would have to recalculate the hashes for the modified block and all following blocks across the network, making unauthorized edits immediately detectable. 

 

3. Decentralization & Consensus Mechanisms 

Decentralization: Instead of relying on one central administrator, identical copies of the ledger are replicated across multiple participating computers (nodes). This removes single points of control, cuts out intermediaries, and lets participants audit transactions independently. 

Consensus Mechanisms: Protocols used by distributed nodes to agree on which transactions are valid before adding new blocks: 

Mechanism 

How Validators Are Chosen 

Key Characteristics 

Proof of Work (PoW) 

Miners compete to solve computationally complex mathematical puzzles. 

High security through computational effort, but consumes substantial electricity. 

Proof of Stake (PoS) 

Validators are selected based on the amount of cryptocurrency they lock up (stake) as collateral. 

Requires significantly less energy than PoW. 

 

4. Real-World Applications 

Smart Contracts: Self-executing programs stored on the blockchain that automatically carry out predefined actions once specific conditions are met. 

Supply Chain Management: Tracks goods end-to-end from manufacturer to consumer to verify origin and improve traceability. 

Healthcare: Secures sensitive medical records while strictly controlling who can access them. 

Banking & Digital Identity: Enables faster cross-border payments with fewer intermediaries and supports tamper-evident digital identity verification. 

 

5. Key Limitations (Exam Review Points) 

Scalability Bottlenecks: Consensus across distributed nodes often results in slower transaction speeds than traditional centralized payment systems. 

High Energy Consumption: PoW-based networks require massive electrical power for mining computations. 

Cost & Complexity: Designing, deploying, and maintaining blockchain infrastructure is expensive and technically demanding. 

Data Immutability Challenges: Because records are permanent by design, correcting mistakes or inaccurate entries once written to the ledger is difficult. 

 

### CONSTRAINT-BASED PROMPT     

Summarize the following article about Blockchain Technology by following these constraints: 

Keep the summary between 120 and 150 words. 

Use simple and clear English. 

Include the definition and working principle of blockchain. 

Mention cryptographic hashing and consensus mechanisms. 

Include at least two real-world applications. 

Mention at least two limitations of blockchain. 

Do not introduce information that is not present in the original article. 

Avoid unnecessary repetition and complex technical explanations. 

Maintain factual accuracy. 

The summary must be suitable for undergraduate students. 

Article: 

[ ARTICLE] 

MODEL OUTPUT:  

Blockchain is a decentralized, distributed digital ledger that stores data securely, transparently, and permanently across a computer network without a central authority. It links chronological blocks, each holding data, a cryptographic hash (a unique digital fingerprint), and the previous block's hash. Because modifying data alters a block's hash and requires updating all subsequent blocks, tampering is easily detected. 

Participants agree on valid transactions using consensus mechanisms like Proof of Work (PoW), where miners solve complex math problems, and Proof of Stake (PoS), which selects validators based on staked cryptocurrency and uses less energy. 

Beyond cryptocurrencies, blockchain supports supply chain product tracking, secure healthcare records, faster cross-border banking, and self-executing smart contracts. However, the technology faces limitations, including slow scalability, high electricity use in PoW networks, expensive and complex implementation, and difficulty correcting inaccurate data once recorded. 

 
### OUTPUT FORMAT-BASED PROMPT     

Summarize the following article about Blockchain Technology for undergraduate students. Present the summary using the following structure: 

Introduction  

Provide a brief definition of blockchain technology. 

 2. How Blockchain Works Explain blocks, cryptographic hashing, and the connection between blocks. 

 3. Key Features : Explain decentralization, transparency, security, and consensus mechanisms. 

 4. Applications: List and briefly explain three real-world applications. 

 5. Limitations: Mention the major challenges associated with blockchain technology.  

6. Conclusion: Provide a short concluding statement highlighting the importance of blockchain. 

Instructions: 

Use simple and understandable English. 

Use bullet points wherever appropriate. 

Keep each section concise and informative. 

Maintain technical accuracy. 

Avoid adding information that is not supported by the article. 

Article: 

[ ARTICLE] 

MODEL OUTPUT: 

1. Introduction 

Blockchain is a distributed digital ledger technology that stores information securely, transparently, and permanently across a network of computers. Unlike traditional databases managed by a central authority, multiple participants maintain identical copies of the data across a decentralized network. 

2. How Blockchain Works 

Blocks: A blockchain consists of blocks linked together in chronological order. Each block holds three core components: data (such as transaction sender, receiver, and amount), a cryptographic hash, and the hash of the previous block. 

Cryptographic Hashing: A cryptographic hash acts as a unique digital fingerprint generated from a block's contents. Even a minor change to the data creates a completely different hash. 

Block Connections: Storing the previous block's hash links the blocks into an interconnected chain. Modifying an earlier block requires updating all subsequent blocks, making unauthorized changes easy to detect. 

3. Key Features 

Decentralization: The ledger is spread across multiple computers with no single central authority controlling the system, reducing reliance on intermediaries. 

Transparency: Network participants can independently verify recorded transactions. 

Security: Interconnected cryptographic hashes make data permanent and tamper-evident. 

Consensus Mechanisms: Rules ensure network participants agree on valid transactions: 

Proof of Work (PoW): Miners solve difficult mathematical problems to validate transactions and add new blocks. 

Proof of Stake (PoS): Validators are chosen based on the cryptocurrency they commit (stake) to the network, generally using less energy than PoW. 

4. Applications 

Supply Chain Management: Tracks products from manufacturers to customers, improving traceability and transparency. 

Healthcare: Maintains secure medical records and controls access to sensitive patient data. 

Banking: Supports faster cross-border transactions while reducing the need for intermediaries. 

5. Limitations 

Scalability: Some networks process transactions more slowly than traditional payment systems. 

High Energy Consumption: Proof of Work networks can require substantial electricity. 

Cost and Complexity: Building and implementing blockchain infrastructure is expensive and technically complex. 

Data Permanence: Once recorded on the ledger, inaccurate information is difficult to correct. 

6. Conclusion 

Blockchain is an innovative technology offering decentralized, transparent, and tamper-evident data management. Despite ongoing challenges with scalability, energy use, and implementation costs, it continues to create valuable opportunities across finance, healthcare, supply chain management, and digital identity management. 

## Algorithm
1. Start the program.
2. Select an Al-powered application such as ChatGPT, Gemini, Claude, or Microsoft Copilot.
3. Select the text summarization task using the article titled "The Basics of Blockchain Technology."
4. Prepare the article as the input text for the Al application.
5. Enter the Basic Prompt to generate a general summary of the article.
6. Apply a Role-Based Prompt by assigning the Al the role of a computer science professor and generate
the summary.
7. Apply a Context-Based Prompt by providing information about the educational platform and its
undergraduate student audience.
8. Apply a Constraint-Based Prompt by specifying word limits, language simplicity, content requirements,
and accuracy restrictions.
9. Apply an Output Format Prompt by specifying the required headings, sections, and bullet-point
structure.
10. Record the generated summaries for each prompting technique.
11. Evaluate the generated outputs based on accuracy, coherence, simplicity, response speed, and user
experience.
12. Compare the results to identify how different prompting techniques influence the quality of Al-
generated summaries.
13. Repeat the experiment using other Al platforms to compare their performance.
14. Draw a conclusion based on the observations.
15. Stop.

## Result
The experiment was successfully performed using five different prompt engineering techniques. It was observed that structured prompts improved the accuracy, relevance, simplicity, and readability of AI-generated summaries compared to basic prompting.

