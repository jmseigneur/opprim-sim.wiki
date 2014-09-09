## Decision Metrics

### Initial Metric

As an initial metric, we have aimed to devise one that is simple enough but still functional, in order to carry out a first battery of tests and simulations and to start collecting probability data and see how it behaves.

Our initial threat metric works by pre assigning a probability of 0,5 to every new threat that is detected or introduced into the system, meaning that the likelihood of that threat happening is 50%, as we don’t count with historic data from where to infer more accurate probabilities for a new threat that has not been seen before.
From there, we keep the count of the amount of times that potential threat has occured, and also we keep the count of the amount of times out of the total that the potential threat has materialized as an actual threat with a bad outcome. With this data, and using the most elemental formula of probability, we compute the probability of a threat as follows:

P_Threat {█(if badOutcomeCount=0 and totalOutcomeCount=1 then 0.5@else,badOutcomeCount/totalOutcomeCount)┤

Until a threat has not been flagged as cleared or as bad outcome, the probability does not get updated, thus meaning that a newly introduced threat keeps its initial 50% likelihood probability until either it has been cleared out if no security incident happened after the AccessRequest or until a security incident is detected related with that AccessRequest. In the former, the probability would go down to 0% and in the later it would raise to 100% according to the previous formula.

### Improved Metric

In order to devise an improved initial threat metric, we have taken as a base the initial threat metric explained in Section 3.2.4. From here, we have combined its basic formula with the trust level of the user making the Access Request in order to obtain a more accurate estimation on whether the probability of the threat happening is high enough to deny the access request or low enough to allow it.

Initially, all the threats are assigned a 0.5 probability as in the initial threat metric, as we don’t have previous historic information about that given threat.

By combining the probability of the threat itself with the trust level of the user, we weight in the likelihood of the user capability of taking good decisions, thus softening the restrictivity of the initial threat metric. The improved threat metric can be seen in the following formula.

P_Threat {█(if badOutcomeCount=0 &and totalOutcomeCount=1 then (0.5 +(1-T_User ))/2@else,(( badOutcomeCount/totalOutcomeCount+(1-T_User )))/2)┤

The aim of this metric is to allow users with high trust levels to slightly take higher risks, as they are more likely to have been involved in requests without security incidents detected and thus more reliable to take wiser decisions. 
