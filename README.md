# The Relationship Between UK GDP and Crime (2001-2020)

Does violent crime fall when the economy grows? This project compares UK GDP with violent crime estimates from the Crime Survey for England and Wales.

## Finding

Between 2001/02 and 2019/20, violent crime fell by 51% and real GDP grew by 34%. The yearly levels are strongly correlated (r = -0.95), but the correlation disappears when year-to-year changes are compared (r = 0.06).

The strong result mostly reflects two long-term trends, so this data does not show that GDP growth reduces violent crime.

![Correlation on levels and on yearly change](images/correlation.png)

## Data

| File | Contents | Source |
|---|---|---|
| `violent_crime.csv` | Violent incidents (thousands), by type | Crime Survey for England and Wales, ONS |
| `uk_real_gdp.csv` | UK GDP in pounds, constant prices | OECD, via [FRED](https://fred.stlouisfed.org/data/NAEXKP01GBA652S) |
| `GDP Data - Sheet1.csv` | UK GDP in current US dollars | World Bank |

`violent_crime.csv` was rebuilt from the saved output of the first version of the notebook, because the original download was no longer available.

## Limitations

- Only 19 years of data
- Crime covers England and Wales, while GDP covers the whole UK
- Survey estimates have sampling error, which makes yearly changes noisy
- Other factors such as policing and unemployment are not accounted for

## Running This Project

1. `pip install -r requirements.txt`
2. Run the notebook from top to bottom
