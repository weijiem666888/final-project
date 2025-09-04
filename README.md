1) Speed Prediction

Goal: Predict Speed2_next (m/s; console also shows km/h).

Models: IDM baseline, Base-LSTM, IDM-LSTM (adds IDM_prediction as a feature).

Run:

python 1_speed_prediction.py


Data: data240918_part1_highway.csv (skip first 5 rows). Needed columns include Time, Speed1, Speed2, IVS1, ....
The script converts speeds to m/s.

Outputs: R² / RMSE / MAE / MSE + improvement rates; figures:
speed_training_loss_curves.png,
speed_model_comparison_LSTM_and_IDM-LSTM.png,
speed_predictions_LSTM_and_IDM-LSTM.png,
speed_prediction_errors_LSTM_and_IDM-LSTM.png,
speed_error_distribution_LSTM_and_IDM-LSTM.png.

2) Position (Trajectory/Displacement) Prediction

Goal: Predict 2D displacement increments displacement_E_next, displacement_N_next.

Models: Base-LSTM, IDM-LSTM (adds IDM_pred_disp_E/N; IDM used as a simulation baseline and for alignment; IDM curves not plotted).

Run:

python 2_trajectory_prediction.py


Data: Same CSV; derives relative_E/N, displacement components, and dt.
Recommendation: convert Speed1/2 to m/s to match dt (seconds) for consistent units.

Outputs: Position RMSE / MAE / MSE, R² (E/N/Total); figures:
training_loss_curves.png,
trajectory_model_comparison_noIDM.png,
east_displacement_predictions_noIDM.png, north_displacement_predictions_noIDM.png,
position_prediction_errors_noIDM.png, position_error_distribution_noIDM.png,
trajectory_visualization_noIDM.png.

Common settings: sequence length = 10; train/test = 80/20; LSTM (hidden 64 × 2 layers, dropout 0.2); Adam (1e-3); MSE loss; fixed random seeds; auto-use GPU if available.
