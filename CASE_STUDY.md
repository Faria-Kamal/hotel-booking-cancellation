# Hotel Booking Cancellation Prediction

**Faria Kamal** | MSc Artificial Intelligence, Birmingham City University

## The question

Could a hotel use information it already has when a guest books to flag reservations that are more likely to be cancelled? The goal was to help staff plan, not to automate decisions about guests.

## What I tested

I used 119,390 historical bookings from two hotels. After cleaning, 86,634 records remained. I left out fields such as reservation status and its date because they tell us how a booking ended. I compared Logistic Regression, Decision Tree, Random Forest and K-Nearest Neighbours with a simple baseline that predicts no cancellation. I also used K-Means to see whether groups with different booking patterns had different cancellation rates.

## What I found

| Final test result | Score |
|---|---:|
| Baseline accuracy | 72.32% |
| Tuned Random Forest accuracy | **79.53%** |
| Precision for cancellations | 73.22% |
| Recall for cancellations | 41.06% |
| F1 for cancellations | 52.61% |

The tuned model beat the baseline by 7.21 percentage points, but caught only about 4 in 10 cancellations. It missed 2,827 cancellations and flagged 720 bookings that did not cancel. The four booking groups had cancellation rates between 15.48% and 36.67%. That shows a difference between groups, not what caused it.

![Confusion matrix from the held-out test set](confusion_matrix.png)

## What I’d do next

Test on more recent bookings, then compare alert thresholds. If missed cancellations cost more than false alerts, I’d test whether catching more cancellations is worth the extra follow-up for staff.

[Notebook](hotel_booking_cancellation_prediction.ipynb) · [Test results](test_results.csv) · [Full methods and setup](README.md)

Data: [Hotel Booking Demand on Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand), based on [António, de Almeida and Nunes (2019)](https://doi.org/10.1016/j.dib.2018.11.126).
