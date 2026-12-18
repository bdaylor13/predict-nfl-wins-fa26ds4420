# predict-nfl-wins-fa26ds4420

# Predicting NFL Wins

DS4420 Project, Fall 2026
Jason Mai, Jack Harmeling, Brady Daylor

Code and data behind our report on predicting whether an NFL team wins a regular-season game, using a Bayesian model, an MLP, and an LSTM.

## Files

```
.
├── Data/
│   ├── nfl_data_processing.ipynb         # Builds the modeling dataset
│   └── data/processed/
│       ├── feature_descriptions.csv      # Description of each feature
│       ├── nfl_team_game_model_data.csv  # Full processed dataset
│       ├── nfl_train.csv                 # 1999-2017
│       ├── nfl_validation.csv            # 2018-2021
│       ├── nfl_test.csv                  # 2022-2026
│       ├── predictions_bayes.csv         # Bayesian model test predictions
│       └── predictions_mlp.csv           # MLP test predictions
├── Methods/
│   ├── nfl_bayesian_model.ipynb          # Bayesian model
│   ├── nfl_mlp_model.ipynb               # MLP
│   └── nfl_lstm_model.ipynb              # LSTM
└── README.md
```

## Data Processing

`Data/nfl_data_processing.ipynb` creates everything in `Data/data/processed/`:

1. Pulls team statistics and game results from nflverse (via `nflreadpy`) for 1999 onward and merges them on `game_id`.
2. Standardizes relocated franchise codes (STL, SD, OAK) so those games are kept.
3. Derives a home indicator and a binary `win` target from final scores. Unfinished games, ties, and playoff games are removed.
4. Builds features: 13 team statistics, plus total offensive yards, total touchdowns, turnover margin, and field goal percentage.
5. Computes three-game rolling averages, season-to-date win rate, and previous-season record, using only earlier games to avoid leakage.
6. Splits chronologically into train (1999-2017), validation (2018-2021), and test (2022-2026).

The result is 14,067 team-game rows from 7,066 games, one row per team per game. See `feature_descriptions.csv` for the full feature list.
