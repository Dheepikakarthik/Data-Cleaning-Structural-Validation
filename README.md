# Data-Cleaning-Structural-Validation
Cleaning the highest-grossing concert tours dataset in Excel
Highest-Grossing Concert Tours: Data Cleaning Project

A beginner data cleaning project in Excel. It takes a messy table of the highest-grossing concert tours and turns it into a clean dataset ready for analysis.

Data source

The data comes from the kaggle website "List of highest-grossing concert tours". Link: https://www.kaggle.com/datasets/amruthayenikonda/dirty-dataset-to-practice-data-cleaning



Columns in the cleaned data

1.Rank-	Position by actual gross
2.Peak-Highest rank the tour has reached (blank if not listed)
3.All Time Peak	Highest all-time rank (blank if not listed)
4.Actual gross	-Gross revenue in US dollars
5.Adjusted gross (in 2022 dollars)-	Gross adjusted for inflation, in US dollars
6.Artist-	Performing artist
7.Tour title-	Name of the tour
8.Start Year-	Year the tour began
9.End Year	-Year the tour ended
10.Shows-Number of shows
11.Average gross-	Average gross per show, in US dollars

Cleaning steps

Fixed text encoding. Re-imported the file as UTF-8 so characters like Ã©, â€“ and Â displayed correctly (for example, Beyoncé and 2023–2024).

Removed footnote markers. Deleted references such as [1] and 2[7] using Find & Replace with the wildcard [*].

Cleaned tour titles. Removed symbols such as †, ‡ and *.

Converted text to numbers. Removed $ and commas from the gross columns so they can be sorted and calculated.
Set the currency format to US dollars instead of the default regional currency.

Split the year range. Used Text to Columns on the en dash (–) to create Start Year and End Year. Single-year tours have the same value in both columns.

Removed the Ref. column, since it only held footnote markers.

Handled missing values. Left blank cells in Peak and All Time Peak empty instead of filling them with 0 or text, so they don't distort sorting or averages.

Checked the result. Confirmed gross values sort in Rank order and that no Start Year is later than its End Year.

Converted the range to an Excel Table for easy filtering and sorting.
