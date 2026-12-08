# EEG-Eye-State-Analysis
EEG eye state: why a 92% random-split score fails on time-based testing

# EEG Eye State Analysis

A data analysis project on EEG brain signals. It shows why a 92% accuracy from a random split falls to chance level when the model is tested on later parts of the recording.

## Question
Can EEG signals alone tell whether the eyes are open or closed?

## Data
- EEG Eye State dataset (UCI Machine Learning Repository), loaded through OpenML.
- 14,980 readings from 14 EEG sensors, recorded from one person in one session.
- Each reading is labeled with the eye state (class_1 or class_2). Check the dataset page to confirm which class means open.
- Check the dataset page for its license. The data is loaded from the internet inside the notebook and is not stored in this repo.

## Method
1. Checked size, missing values and class balance.
2. Removed sensor spikes (readings outside the 0.5% to 99.5% range of any sensor). This dropped 890 of 14,980 rows (5.9%).
3. Compared sensors across the two classes with charts.
4. Trained a random forest and tested it three ways:
   - random split
   - time split (train on the first 70%, test on the last 30%)
   - block cross-validation (10 time blocks, each held out in turn)
5. Compared every result with a simple baseline: always guess the most common class.

## Results
| Test | Result |
|---|---|
| Random split accuracy | 92.0% |
| Time split accuracy | 52.7% |
| Time split balanced accuracy | 58.8% |
| Best constant guess on the test part | 74.1% |
| Block cross-validation, mean accuracy | 49.3% (range 21.0% to 67.0%) |
| Block cross-validation, mean balanced accuracy | 0.50 (9 blocks with both classes) |

Full numbers are in `results.csv` and `block_results.csv`.

## What this means
- The 92% score is inflated. Neighbouring readings are almost identical, so a random split puts near-copies of test rows into training.
- On later parts of the recording the model scores below the constant guess and at chance level on balanced accuracy.
- The class mix changes strongly across the recording. One block is entirely one class, and several others are over 90% one class.
- Conclusion: this raw-voltage model shows no reliable ability to predict eye state across time.

## Limits
- One person, one session.
- Raw single readings are a weak feature for EEG. This result does not show that eye state cannot be predicted from EEG in general.
- The cause of the failure (signal drift or changing class mix) is not proven.

## Run it
[Open in Colab](https://colab.research.google.com/github/ruchijayaswal-phd/eeg-eye-state-analysis/blob/main/eeg_eye_state.ipynb)

Or on your computer:
`pip install pandas numpy matplotlib seaborn scikit-learn scipy`
Then open `eeg_eye_state.ipynb` in Jupyter or VS Code.

## Files
- `eeg_eye_state.ipynb`: the full analysis
- `results.csv`: summary numbers
- `block_results.csv`: results for each time block

## Author
Dr. Ruchi Jayaswal, PhD in Computer Science and Engineering.
