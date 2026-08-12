

# Python Data Analytics Challenge Overview

In groups of 2–3, you'll source a dataset, explore and clean it, and develop an annotated Jupyter Notebook that analyses it and tells a clear story through data. Your notebook is your presentation; narrative flow and clear signposting (through use of markdown cells) matter as much as the code.

This challenge is a chance to practise both Python skills (exploring, cleaning, merging, and visualising data) and presentation/data storytelling skills (framing a research question, structuring a beginning-middle-end narrative, and tying your findings to real business relevance).

Presentations should be around 15 minutes.

## Challenge Instructions

### 1) Source your data

You are not restricted to a fixed set of datasets. You may choose a dataset from the following data sources, or use data from any credible source.

https://kaggle.com

https://archive.ics.uci.edu/datasets/

https://www.openml.org/search?type=data&sort=runs&status=active

https://datasetsearch.research.google.com/

https://datahub.io/collections

https://www.earthdata.nasa.gov/data/catalog

https://github.com/awesomedata/awesome-public-datasets

As a group, you might want to briefly explore more than one dataset before settling on the one you'll use for the rest of the project.

### 2) Explore the data

Find out about the:

- Shape of the data / size of the data.
- Column names.
- Data types over columns.
- Unique values in each column.
- Statistics about columns of interest, such as:
  - Min values
  - Max values
  - Average values

### 3) Choose a dataset to work with

Once you have investigated the data available to you, choose one dataset (or combination of datasets) to focus on for the remainder of the project.

### 4) Define your research question

Before diving deep into cleaning and visualising the data, take some time as a group to decide on a research question or story for your analysis. Discuss:

- What story would you like to tell with this data?
- What question are you trying to answer?

Having a research question in mind early will help focus your cleaning and visualisation work, though you may refine or adjust it as you learn more about the data.

### 5) Clean and process the data

Ask the following questions:

- Are all numeric columns encoded as numeric (int/float)?
- Do you want to rename any columns to make analysis easier?
- Do you want to drop any columns that are irrelevant to your analysis?
- Are there any missing values? If so, decide on a way to deal with them.
- Are there any duplicated rows?

**Merge datasets if relevant.** If your research question would benefit from combining more than one dataset (e.g. joining on a shared key such as country, customer, date, or product), consider merging them at this stage. Think about:

- What column(s) the datasets can be joined on.
- Whether the join should keep all rows from one dataset, only matching rows, or all rows from both.
- Whether merging introduces new missing values or duplicates that need handling.

### 6) Perform visualisations on the data

Use Python data visualisation tools to explore and communicate patterns in your data. You are free to use whichever library or combination of libraries suits your analysis best — for example Matplotlib, Seaborn, Plotly, or any other Python visualisation library you're interseted in.

Treat early visualisation as exploratory — don't spend too long refining or perfecting any one chart before you've settled on your narrative (step 4). Once your story is clear, return to refine the visualisations that best support it.

Have a look at [this site](https://ft-interactive.github.io/visual-vocabulary/) and discuss with your group which visuals will suit your data and your narrative.

### 7) Develop your story 
- Read about [data storytelling](https://www.microsoft.com/en-us/power-platform/products/power-bi/topics/data-storytelling)
- Consider the order of your visualisations, and how the narrative flows. Stories have a start, a middle, and an end: how will you structure the story? It might help to review the seven types of stories outlined by [this Tableau page](https://help.tableau.com/current/pro/desktop/en-us/story_best_practices.htm) — storytelling principles are the same regardless of the technology you are using.
- Have a look at [these examples of story structures](https://public.tableau.com/app/profile/ben.jones/viz/WorldPopulationDay/1_ChangeOverTime?:embed=y&amp;:display_count=yes)

### 8) Plan Your Presentation

You will not be creating slides: your Jupyter notebook itself is your presentation tool. You'll present directly from it, so its structure and flow matter as much as the analysis inside it.

### Ensure there is an introduction section

At the very top of your notebook, add a markdown section that introduces your work:

- **Your research question** — what you set out to answer.
- **Context** — what dataset(s) you used and why.
- **Business relevance** — why should the audience care? Who would find this useful (e.g. product, risk, marketing, leadership), and what decision or problem does it relate to?

### Structure the walkthrough

- Order cells so they build toward your conclusion, not the order you happened to write them in.
- Use markdown cells to signpost what's coming and why it matters, not just what the code does.
- End with a short conclusion that revisits the business relevance from your introduction.

### Prepare to present live

- Agree who presents which section and rehearse the handoffs.
- Trim or skip over mechanical steps (e.g. long cleaning code) to keep focus on the story.
- Time yourselves to stay within your slot.

- Use Jupyter markdown cells to add context for your code and visualisations.
- Edit the order of cells so that the story flows.
- Refactor your code to make it as simple and readable as possible.

## Stretch Goals

If you have more Python experience and want to push further, consider attempting one or more of the following. These are optional and should only be tackled once the core steps above are complete.

**1) Add statistical rigour or predictive modelling**

Go beyond descriptive visualisation into inferential statistics or a simple model — for example, fitting a basic regression/classification model (e.g. predicting customer churn, credit risk, or transaction value) using `scikit-learn`, and evaluating it properly (train/test split, appropriate metrics).

**2) Build an interactive dashboard or app**

Turn the static analysis into something a stakeholder could actually use — e.g. a lightweight interactive dashboard using `Plotly Dash`, `Streamlit`, or `ipywidgets` inside the notebook, allowing a user to filter by date range, region, or product category and see the visuals update live. 

**3) Enrich the dataset with an external data source or API**

Pull in an additional live or public data source to add context — e.g. joining exchange rate data, interest rate data, or inflation figures from a public API (such as the Bank of England or ONS) onto your primary dataset, and exploring how that external factor relates to trends in your data. This introduces working with APIs and real-world data integration, a common task in analytics roles.

