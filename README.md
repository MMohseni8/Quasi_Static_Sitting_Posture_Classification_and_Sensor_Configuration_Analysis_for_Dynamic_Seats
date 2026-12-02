# Quasi-Static Sitting Posture Classification and Sensor Configuration Analysis for Dynamic Seats

Dynamic seating systems enable combined body and seat movements, making accurate sitting posture classification challenging. This study developed and evaluated a sensor-based framework for classifying quasi-static sitting postures on a dynamic seat using force-sensing resistor (FSR) voltage signals and accelerometer measurements.

Seven machine learning (ML) models (Transformer, CNN, TCN, LSTM, GRU, Decision Tree, and KNN) were evaluated under two classification configurations involving 21 and 11 postures. The Transformer model achieved the highest observed classification accuracy of 74.10% for the 21-posture configuration, while the GRU model achieved the highest observed classification accuracy of 84.97% for the 11-posture configuration. However, no statistically significant pairwise differences were identified among the seven classifiers in either configuration. Moreover, a support vector classifier (SVC) was evaluated as an additional traditional ML baseline, achieving classification accuracies of 73.65% and 80.97% for the 21- and 11-posture configurations, respectively. Statistical comparisons were limited to the seven original classifiers. The classification performance of the GRU model under the 11-posture configuration remained relatively stable across different window and step sizes, while the removal of 14 FSRs resulted in minimal reductions in classification accuracy.

These findings demonstrate the feasibility of quasi-static sitting posture classification under controlled laboratory conditions using a reduced sensor configuration, with potential hardware cost savings, providing a foundation for future intelligent seating systems.


## Citation

The full citation and DOI will be provided upon publication.
