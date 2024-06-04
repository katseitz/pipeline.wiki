# `AIB_rest`
Finishes processing the resting state fMRI data and extracts AIB (and other) networks. Motion is managed by censoring frames were [ffd](https://www.sciencedirect.com/science/article/pii/S1053811920303529) exceeds .1. 

# `MID_standard`
Finishes processing the MID data fMRI and extracts the below contrasts.
* Anticipation Win 1.5/5 - Anticipation Win 0
* Anticipation Lose 1.5/5 - Anticipation Lose 0
* Anticipation Win 1.5/5 - Anticipation Lose 1.5/5 
* Reward Win 1.5/5 Hit - Reward Win 0 Hit
* Reward Win 1.5/5 Miss - Reward Win 0 Miss
* Reward Lose 1.5/5 Hit - Reward Lose 0 Hit
* Reward Lose 1.5/5 Miss - Reward Lose 0 Miss
* Reward Win 1.5/5 Hit - Reward Lose 1.5/5 Hit
* Reward Win 1.5/5 Miss - Reward Lose 1.5/5 Miss
