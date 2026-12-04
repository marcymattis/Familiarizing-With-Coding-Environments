# AI Assistance Documentation
## LinkedIn Post Analyzer Project

**Student:** Marcy Mattis
**Course:** Turing College - AI as a Coding Assistant
**Project:** LinkedIn Post Analyzer
**AI Assistant:** Microsoft Copilot
**LLM Provider:** Google Gemini

---

## 1. Project Overview

The objective of this project was to complete a Python program
that analyzes LinkedIn posts using a large language model (LLM).

The program evaluates:
- The main topic of the post
- The intended audience
- How engaging the post is
- The value provided to readers
- Suggestions for improving the post

The project was completed using GitHub Codespaces,
Jupyter Notebook, Python, Microsoft Copilot, and the Gemini API.

## 2. How I Used AI Assistance

I used Microsoft Copilot throughout the project to help me
understand the Python code, complete the eight mini-tasks,
configure the API connection, and troubleshoot potential issues.

Rather than asking AI to write the entire program, I worked
through the provided notebook one mini-task at a time.

I also asked questions to understand why particular Python
commands were necessary.

## 3. AI Prompts and Questions

The following are representative questions and requests from
my AI-assisted work. Some have been shortened or summarized
for documentation purposes.

### Mini-task 1: Installing the OpenAI Package

Asked AI:
- How do I install the OpenAI Python package in Jupyter Notebook?
- How do we know which package name to use?

AI helped explain the %pip install command and the purpose
of installing Python packages.

### Mini-task 2: Importing Packages

Asked AI:
- How do I import the OpenAI class and getpass function?
- Why does nothing appear when I run the import statements?

AI explained that importing a package makes its functionality
available without necessarily displaying output.

### Mini-task 3: Creating the Analysis Prompt

Asked AI to help complete a function that analyzes a LinkedIn
post rather than rewriting it.

The prompt was designed to evaluate the post's topic,
audience, engagement potential, reader value, and possible
improvements.

AI also explained how Python f-strings insert variables
into text.

### Mini-tasks 4 and 5: Connecting the Prompt and Model

Asked AI:
- How do I call the prompt function from another function?
- Which AI model should I use?
- How do I specify the model name in Python?

AI helped connect the functions and configure the model
selection.

### Mini-task 6: Collecting User Input

Asked AI how to use input() to request a LinkedIn post.

AI explained how the input function collects text and stores
it in a variable.

### Mini-task 7: Connecting to the Gemini API

Asked AI:
- What is an API key?
- Can I use Gemini instead of OpenAI?
- Why does the program use the OpenAI package with Gemini?
- How should I modify the connection settings?
- Is my Python indentation correct?

AI helped configure the Gemini API connection using base_url.

The getpass() function was used to request the API key
without displaying it in the notebook code.

### Mini-task 8: Requesting the Analysis

Asked AI how to call get_insights_from_llm() using the
API client and LinkedIn post.

AI explained how the function sends the request and
returns the analysis.

## 4. Testing the Program

I tested the completed program using a fictional LinkedIn
post about automation and financial reporting.

The test post discussed how automation can improve accuracy,
consistency, exception handling, and efficiency.

The program successfully:
1. Accepted the LinkedIn post.
2. Requested the Gemini API key.
3. Connected to Google's Gemini API.
4. Sent the analysis prompt and post to the LLM.
5. Returned a written analysis.

The analysis identified the intended audience as finance
professionals and business leaders.

It evaluated the post's engagement potential and recommended
improving formatting and including more specific examples.

The output demonstrated that the program performed the
required analysis rather than rewriting the post.

## 5. Why I Selected Gemini

I initially configured the program for OpenAI.

After reviewing the available options, I selected Google
Gemini because Google AI Studio offered an API free tier
suitable for testing this project.

I learned that the OpenAI Python package can communicate
with Gemini using a compatible API endpoint.

This required changing the model name and adding a base_url
to the API client configuration.

## 6. What I Learned

This project helped me better understand:

- How Python packages are installed and imported
- How functions work together
- How variables store information
- How prompts guide an LLM's responses
- How APIs allow programs to communicate with AI services
- How API keys authenticate requests
- Why Python indentation matters
- How to test AI-assisted code
- How to save and manage project files using GitHub

## 7. Advantages and Limitations of AI Assistance

### Advantages

AI assistance made it easier to understand unfamiliar
Python concepts and complete the project without extensive
programming experience.

Working through individual mini-tasks helped me understand
the program instead of simply copying an entire solution.

### Limitations

AI-generated code still requires review and testing.

Code suggestions may contain errors, use outdated syntax,
or require changes for a particular API provider.

The LinkedIn analysis is also subjective. The LLM can
evaluate the content and suggest improvements, but it
cannot guarantee that a post will receive high engagement.

Testing the actual program was necessary to confirm that
the API connection and analysis worked.

## 8. Project Outcome

The LinkedIn Post Analyzer was successfully completed
and tested using Python, Jupyter Notebook, and Gemini.

Microsoft Copilot was used as a coding assistant to help
complete the provided mini-tasks, explain the code, and
support troubleshooting.

The completed notebook is saved in my GitHub repository.

## 9. Project Links

**GitHub Repository:**
https://github.com/marcymattis/Familiarizing-With-Coding-Environments

**Completed LinkedIn Analyzer Notebook:**
https://github.com/marcymattis/Familiarizing-With-Coding-Environments/blob/main/AIB_LinkedIn_Post_Analyser.ipynb