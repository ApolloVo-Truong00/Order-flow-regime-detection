# Market Microstructure Project

This repository contains my work on a market microstructure modelling project, with a focus on order imbalance, regime-based models, Markov-chain approaches, and sequential detection methods. 

## Repository structure

- `Market_Regime_Change_Detection.ipynb` — Main project notebook for the purpose of presenting.
- `Market_Regime_change_Detection_Exploratory.ipynb` — The exact same as Market_Regime_Change_Detection PLUS exploratory simulations, small code examples, etc. 
- `Cartea_notes.pdf` — Notes from Cartea et al., with emphasis on market making, order imbalance, market order arrivals, and regime-based modelling.
- `Hasbrouck_notes.pdf` — Notes from Hasbrouck, covering the Roll model, short-run price behaviour, and univariate time-series ideas relevant to the project.
- `Final_model_scratchwork.pdf` — Handwritten notes on the modelling choices that I identified prior to the start of working on the "final model". 
- `LOG.md` — Dated log of the project, especially aspects that forced me to step back and think -- this is mostly composed of thoughts and ideas related to modelling choices. A lot of the work done behind the scenes don't show up anywhere else but here. 

## Project direction

The project develops from a simple baseline model toward a richer regime-based model of market behaviour. The main motivation is to use observable market information, particularly order imbalance, to infer the probability of the market being in different regimes.

The literature notes are included to document the theoretical and empirical motivation behind the modelling choices used in the project.
