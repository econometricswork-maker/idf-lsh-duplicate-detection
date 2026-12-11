
# IDF-weighted LSH for product duplicate detection

Finds duplicate TV listings across four Web shops. Products are represented by title shingles weighted by inverse document frequency (IDF), Locality-Sensitive Hashing (LSH) selects candidate pairs, and a logistic regression classifier decides which candidates are duplicates. Minhash and LSH are implemented from scratch.

## Structure
- All files are in the `Text Mining/` folder.
- `text.ipynb`: the whole pipeline, in order:
  - data cleaning and product representation (shingles, size, refresh rate and resolution tokens)
  - IDF weighting, minhash and LSH
  - classifier and its features
  - 2-fold cross-validation of the settings inside each bootstrap
  - evaluation over 20 bootstraps (PC, PQ, F1*, F1 against the fraction of comparisons)
  - figures, scalability timing, IDF vs no weighting, MSMP+ baseline and routing
- `TVs-all-merged 2.json`: the dataset (1,624 TV listings from 4 shops)
- `figures/`: figures used in the paper

## How to use
1. Install Python 3 and the packages:
   `pip install numpy pandas matplotlib scikit-learn`
2. Keep `TVs-all-merged 2.json` in the same folder as the notebook.
3. Open `text.ipynb` in Jupyter or VS Code and choose Run All. A full run takes a few minutes, and the figures are saved to `figures/`.
