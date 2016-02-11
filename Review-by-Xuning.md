## Loading and preprocessing the data

Good.

## What is mean total number of steps taken per day?

* Good use of breaks of 20, which is larger than default. This made the histogram look finer.

* The display of mean and median of dates is a bit confusing and unneeded.  Is it independent of total steps? Yes, it is. But displaying it together with total steps could also make people think the median steps also happens on the median date.

## What is the average daily activity pattern?

* For 

> meanSteps <- aggregate(na.omit(activity)$step, list(na.omit(activity)$interval), FUN = "mean"),

a simpler way:

> meanSteps <- aggregate(activity$step, list(activity$interval), FUN = "mean", na.rm=TRUE) 

* I used similar way to extract the max interval, but was informed that which.max is simpler.

## Imputing missing values

* I have a concern regarding aggregate. Since NA values have to be ignored by it, as seen in

> meanSteps <- aggregate(na.omit(activity)$step, list(na.omit(activity)$interval), FUN = "mean"), 

the meanSteps could miss some intervals if all steps of a same interval happened to be NA. So number of rows for meanSteps could be shorter than number of unique intervals. In that case, 

> activity2$steps <- ifelse(is.na(activity2$steps), activity2$MeanStep, activity2$steps)

could have problem, right?

* Good use of ifelse function.

## Are there differences in activity patterns between weekdays and weekends?

* Again your use of ifelse here is very nice:

> activityImputedWD$wd <- ifelse(weekdays(activityImputedWD$date) %in% c("Saturday", "Sunday"), "Weekend", "Weekday")
 
* Chart is good.