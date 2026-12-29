# Code and data

***AI in Demand Forecasting for Supply Chain Management: A Hands-on Guide***  
First Edition, Corrected. By Charles C. Luo. ISBN 9798158374852 (paperback; there is also a Kindle edition), distributed by Amazon.  
Book website: https://scmaiteaching.org/demand-forecasting-hands-on-guide/  
DOI of the book's code and data, version 1.0.0: https://doi.org/10.5281/zenodo.25732207

This folder holds the notebooks and data behind the results in Chapters 2 to 6. The notebooks are stored with their output, which is where the results printed in those chapters come from. Notebooks of the original first edition, posted elsewhere earlier, give results that are no longer the book's.

You don't need to copy code from the book: these notebooks contain the code of Chapters 2 to 6, all but the short sketch in Appendix 3.C.

## Notebooks

| Chapter | Notebook | What it holds | Run it |
|---|---|---|---|
| 2 | `ch2-descriptive stats.ipynb` | Descriptive statistics, Figure 2.1, Appendix 2.A | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/ch2-descriptive%20stats.ipynb) |
| 2 | `EMA.ipynb` | Exponential smoothing with a trend (Holt), Appendix 2.B | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/EMA.ipynb) |
| 2 | `ARIMA.ipynb` | ARIMA(5,1,0), Appendix 2.C | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/ARIMA.ipynb) |
| 2 | `ch2-exercise.ipynb` | The exercise | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/ch2-exercise.ipynb) |
| 3 | `RNN.ipynb` | The RNN | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/RNN.ipynb) |
| 3 | `LSTM.ipynb` | The LSTM | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/LSTM.ipynb) |
| 3 | `Table3_1.ipynb` | Table 3.1 and Figure 3.5: six methods on the same 220 test days | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/Table3_1.ipynb) |
| 3 | `App3A_RNN.ipynb` | Appendix 3.A: the RNN, step by step | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/App3A_RNN.ipynb) |
| 3 | `App3B_LSTM.ipynb` | Appendix 3.B: the LSTM, step by step | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/App3B_LSTM.ipynb) |
| 3 | `ch3-exercise.ipynb` | The exercise | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/ch3-exercise.ipynb) |
| 4 | `Random Forest.ipynb` | The random forest; Appendices 4.A and 4.B | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/Random%20Forest.ipynb) |
| 4 | `ch4_exercise.ipynb` | The exercise | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/ch4_exercise.ipynb) |
| 5 | `Gradient-Boost.ipynb` | XGBoost | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/Gradient-Boost.ipynb) |
| 5 | `ch5_appendix_5B.ipynb` | Appendix 5.B: XGBoost, step by step | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/ch5_appendix_5B.ipynb) |
| 5 | `ch5_appendix_5C.ipynb` | Appendix 5.C: tuning | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/ch5_appendix_5C.ipynb) |
| 5 | `ch5_appendix_5E.ipynb` | Appendix 5.E: added features and regularization | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/ch5_appendix_5E.ipynb) |
| 6 | `ch6_1_descriptive.ipynb` | Figures 6.1 to 6.5 | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/ch6_1_descriptive.ipynb) |
| 6 | `ch6_2_initial_model.ipynb` | The first model, an LSTM; tests for non-linearity | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/ch6_2_initial_model.ipynb) |
| 6 | `ch6_3_anomaly_detection.ipynb` | Anomaly detection | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/ch6_3_anomaly_detection.ipynb) |
| 6 | `ch6_4_iterative_selection.ipynb` | The first XGBoost model | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/ch6_4_iterative_selection.ipynb) |
| 6 | `ch6_5_final_selection.ipynb` | The tuned XGBoost model | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/ch6_5_final_selection.ipynb) |
| 6 | `ch6_6_scenario_analysis.ipynb` | Temperature scenarios | [Open in Colab](https://colab.research.google.com/github/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_First_Edition_Corrected/ch6_6_scenario_analysis.ipynb) |

Chapters 1 and 7 have no code. The exercise of Chapter 5 starts from `Gradient-Boost.ipynb`; the [student companion](https://github.com/charlesluo22/demand-forecasting/tree/main/Demand_Forecasting_Student_Companion) has a version with hints. The project of Chapter 6 uses a Kaggle dataset, which you download with your own account.

## Data

All data are synthetic, generated by code.

| File | Chapters |
|---|---|
| `demand_data.csv` | 2, 3 |
| `demand_data_exercise.csv` | 2, 3 (exercises) |
| `random_forest.csv` | 4 |
| `xgb_temperature_data.csv` | 5 |
| `comprehensive_supply_chain_data_with_weather_spike.csv` | 6 |

In Colab, the notebooks read the data from the addresses printed in the book, in the folder `data` of the GitHub repository, https://github.com/charlesluo22/demand-forecasting. On your own computer they use the copies in this folder's own `data/`, which are the same files. `data/DATA.sha256` holds their checksums.

## Running a notebook

- **In Google Colab:** click "Open in Colab" beside the notebook's name in the table above, sign in with a Google account, and choose Runtime, then Run all. The results you see before that are the ones saved with the notebook. The link opens the current version on GitHub. If it doesn't work, choose File, then Upload notebook in Colab, and pick the notebook's file. Colab already has most of the libraries. If an import fails, install that library with `pip`, as the book's section on Google Colab shows. You don't need a GPU or TPU: leave the runtime type on CPU. New to Colab? See the [setup sheet](https://github.com/charlesluo22/demand-forecasting/blob/main/Demand_Forecasting_Student_Companion/student_setup.md).
- **If Colab says "Failed to assign a backend":** this comes from Google, not from the notebook. Colab has no free machine for your account at the moment, usually after many notebooks in a short time. Wait a few hours, or use another Google account. To avoid it, run one notebook at a time, and choose Runtime, then Disconnect and delete runtime, before you open the next.
- **On your own computer:** with Python 3.11. If you don't have this folder yet, download the whole repository (on its front page: Code, then Download ZIP) and unpack it. In this folder run `pip install -r requirements.txt notebook`, then `jupyter notebook`, and open the notebook. It uses the files in `data/`, which is next to it. The stored results were made on a Mac with Apple silicon; other computers have not been tried.

Each notebook's first cell names the versions its stored results were made with, and the second prints yours.

With other versions, or on another computer, the results can differ slightly. Those of the neural networks (Chapters 3 and 6) can differ by more.

## Your own sales history

The book's Call to Action suggests trying the code behind Table 3.1 on your own data:

1. Save a CSV file with two columns headed `Date` and `Demand`, one row per day, the oldest day first.
2. Open `Table3_1.ipynb` in Colab and upload your file there (the folder icon on the left), if your company's rules allow it.
3. In the line that begins with `url`, put your file's name between the quotation marks in place of the web address.
4. Run the cells from the top down to the one that prints Table 3.1. The cell after it describes the spikes in the book's own data and can stop with an error on yours; leave it out. If some of your days have no sales, ignore the MAPE column: it divides by the demand.

## License

The notebooks in this folder, with the output and charts stored in them, and the data are released under the MIT License; see `LICENSE`. The license does not cover the text and figures of the book itself.
