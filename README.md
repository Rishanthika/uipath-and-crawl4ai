UiPath Automation Projects

Overview This repository documents the automation workflows developed using UiPath Studio as part of hands-on learning and applied automation practice. The automations focus on web data extraction, local system automation, file handling, and email-based notifications, demonstrating practical Robotic Process Automation (RPA) use cases commonly adopted in industry.

Tools & Technologies Used UiPath Studio UiPath Recorder (Modern)

Data Scraping Wizard Excel Activities File System Activities Email Automation (SMTP / Outlook) Selectors & UI Explorer Control Flow Activities

Automations Implemented

Website Data Scraping Automation Automated extraction of structured data from dynamic websites using UiPath Data Scraping Wizard. Handled pagination and repeated UI patterns. Extracted data stored into a DataTable and exported to Excel for further processing. Used modern selectors and browser automation techniques.
Key Activities Used Open Browser Extract Structured Data Write Range Close Tab / Close Browser

Local File System Automation Automated monitoring and management of local directories. Processed files based on file type and naming patterns. Automatically moved, copied, or organized files into target folders.
Example Use Cases Moving all PDF files to a specific folder Organizing downloaded files based on extension

Key Activities Used For Each File in Folder If Condition Move File Copy File Path Exists

File Reading and Data Processing Automation Automated reading of local files such as text files and Excel files. Performed conditional checks and basic content analysis. Logged execution details for traceability and debugging.
Key Activities Used Read Text File Read Range Assign Log Message If / Switch

Email Notification Automation Automated email notifications based on task completion or file availability. Triggered emails when specific conditions were met (e.g., file created, task completed). Used secure email configuration methods.
Key Activities Used Send Outlook Mail Message or Send SMTP Mail Message Path Exists Build String

End-to-End Automation Workflow Integrated web scraping, file processing, and notification into a single automated workflow. Ensured proper sequencing and exception handling. Implemented logging to track execution status.
Workflow Flow Open and scrape website data Save extracted data to local system Process or validate stored data Send notification email upon successful execution Control Flow & Error Handling Used control flow activities to manage execution logic. Implemented conditional branching and looping mechanisms. Applied logging for monitoring and debugging automation runs.

Activities Used Try Catch If For Each While Delay

Skills Demonstrated Robotic Process Automation (RPA) Web automation and data extraction File system automation Email-based workflow notifications UiPath selectors and UI handling Workflow orchestration and debugging

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Crawl4AI Deep Crawling Framework This project implements a deep web crawling pipeline using Crawl4AI, designed to systematically crawl, extract, and structure large-scale web data for downstream AI and analytics tasks. The focus of the project is on controlled deep crawling, intelligent link traversal, and structured content extraction rather than shallow or surface-level scraping.

Project Overview Modern AI systems require large volumes of high-quality textual data. Simple crawlers often fail to capture contextual depth, internal link hierarchies, and structured content. This project demonstrates how Crawl4AI can be used for deep crawling, enabling the extraction of meaningful content across multiple levels of a website while maintaining crawl efficiency and data relevance. The implemented pipeline crawls web pages recursively, processes extracted content, and stores it in a structured format suitable for further natural language processing or AI model training.

Objectives Perform deep crawling beyond single-page scraping Systematically traverse internal website link structures Extract clean, structured textual content Avoid redundant crawling and infinite loops Prepare high-quality data for AI and NLP applications

The project includes the following completed components: Deep Crawling Logic Recursive crawling of web pages up to a defined depth Controlled traversal to ensure only relevant internal links are followed Prevention of duplicate page crawling using URL tracking Crawl4AI Integration Use of Crawl4AI framework for scalable and efficient crawling Configuration of crawling rules and depth limits Extraction of meaningful textual content rather than raw HTML Content Extraction and Cleaning Removal of irrelevant elements such as navigation bars and scripts Extraction of main page content for downstream processing Text normalization and cleaning for AI readiness Data Structuring Storage of crawled content in structured formats Preservation of page metadata such as source URL and crawl depth Dataset organization suitable for NLP, RAG, or LLM pipelines Performance Control Depth and breadth control to manage crawl size Efficient handling of large websites Graceful handling of inaccessible or broken links Deep Crawling Workflow

The implemented workflow follows these steps: Initialize crawl configuration using Crawl4AI Start crawling from a seed URL Extract page content and metadata Identify valid internal links Recursively crawl linked pages up to the specified depth Store cleaned and structured content for further use Use Cases

This project can be extended or directly used for: Building datasets for large language models Knowledge base creation Retrieval-augmented generation (RAG) Web-scale text analytics Domain-specific corpus construction

Technologies Used Python Crawl4AI Requests and HTTP handling libraries BeautifulSoup or equivalent parsing tools Jupyter Notebook for experimentation

Results Successful deep crawling of websites beyond surface pages Structured, cleaned textual datasets suitable for AI pipelines Efficient traversal with minimal redundancy Reproducible crawling workflow using Crawl4AI

Limitations Crawl depth limited to prevent excessive resource usage Website restrictions such as robots.txt may limit access JavaScript-heavy pages may require additional rendering support

Future Enhancements JavaScript rendering support using headless browsers Intelligent relevance scoring for link prioritization Integration with vector databases Direct pipeline integration with LLMs and RAG frameworks Incremental crawling and update detection

Outcome This project demonstrates practical implementation of UiPath RPA workflows to automate repetitive and rule-based tasks, aligning with real-world enterprise automation scenarios such as data collection, file management, and automated reporting.
