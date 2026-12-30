# Data Analysis Agent

A LangChain agent that profiles a CSV file, writes Python code and runs it to answer a question about the data.

> **Status:** study project. It does not come from client work, and it has no production results.

## What is in the repository

- `auto_ds/scientist.py`: an agent with two tools, one to profile the data and one to run code.

## Known limits

- **Security:** the code written by the model runs on your machine without a sandbox. Use it only in an isolated environment.
- It does not tune models or write a business report.
- It was not compared with human analysts.
- The code names a Gemini 1.5 model. Check which models are available before you run it.
- There are no automated tests.

## License

[MIT](LICENSE)

---

Jhon Martinez · [LinkedIn](https://www.linkedin.com/in/jhon-e-martinez/) · [Portfolio](https://jhondados.github.io/portfolio/)
