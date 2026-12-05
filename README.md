# The Relationship Between Educational Achievements and Quality of Life in Rural Nepal
<!-- Edit the title above with your project title -->

## Project Overview
This project explores the relationship between educational achievement and quality of life in rural Nepal. By using data from the 2022 Nepal Demographic and Health Survey, the World Bank, and UNESCO, I have a chance to see how education relates to household wealth, electricity access, and drinking water sources.

I used Python libraries like Pandas, Matplotlib, Seaborn, Plotly, and Scikit-learn to clean and process the data for regression analysis, create visualizations, and develop machine learning models.

I also compared four models to see whether household characteristics could help predict education level. Overall, this project helped mt to identify patterns between achievement and household living conditions.
## Self Assessment and Reflection

<!-- Edit the following section with your self assessment and reflection -->

### Self Assessment
<!-- Replace the (...) with your score -->

| Category          | Score    |
| ----------------- | -------- |
| **Setup**         | 10 / 10 |
| **Execution**     | 18 / 20 |
| **Documentation** | 8 / 10 |
| **Presentation**  | 26 / 30 |
| **Total**         | 62 / 70 |

### Reflection
<!-- Edit the following section with your reflection -->

#### What went well?
I was able to combine multiple data sources and use Python. I successfully cleaned the dataset by filtering to focus on rural households and created multiple visualizations to identify patterns.
#### What did not go well?
My biggest challenge was the imbalance between education groups, especially the small number of higher-education levels. This affected the machine learning results.
#### What did you learn?
I learned to get a better understanding of machine learning techniques like group-based data splitting and training and testing data. 
#### What would you do differently next time?
I would spend more time exploring and selecting relevant variables before the machine learning process. I would also consider more household and community characteristics to see if that can improve prediction performance.

---

## Getting Started
### Installing Dependencies

To ensure that you have all the dependencies installed, and that we can have a reproducible environment, we will be using `pipenv` to manage our dependencies. `pipenv` is a tool that allows us to create a virtual environment for our project, and install all the dependencies we need for our project. This ensures that we can have a reproducible environment, and that we can all run the same code.

```bash
pipenv install
```

This sets up a virtual environment for our project, and installs the following dependencies:

- `ipykernel`
- `jupyter`
- `notebook`
- `black`
  Throughout your analysis and development, you will need to install additional packages. You can can install any package you need using `pipenv install <package-name>`. For example, if you need to install `numpy`, you can do so by running:

```bash
pipenv install numpy
```

This will update update the `Pipfile` and `Pipfile.lock` files, and install the package in your virtual environment.

## Helpful Resources:
* [Markdown Syntax Cheatsheet](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
* [Dataset options](https://it4063c.github.io/guides/datasets)