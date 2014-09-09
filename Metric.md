## Threat Metrics

### Initial Metric

As an initial metric, we have aimed to devise one that is simple enough but still functional. Our initial threat metric works by pre assigning a probability of 0.5 to every new threat that is detected or introduced into the system, meaning that the likelihood of that threat happening is 50%, as we don’t count with historic data from where to infer more accurate probabilities for a new threat that has not been seen before.
From there, we keep the count of the amount of times that potential threat has occurred, and also we keep the count of the amount of times out of the total that the potential threat has materialized as an actual threat with a bad outcome. With this data, and using the most elemental formula of probability, we compute the probability of a threat as follows:

![Initial metric](https://github.com/jmseigneur/opprim-sim/blob/master/Muses%20Sim/images/initialmetric.png)

Until a threat has not been flagged as cleared or as bad outcome, the probability does not get updated, thus meaning that a newly introduced threat keeps its initial 50% likelihood probability until either it has been cleared out if no security incident happened after the AccessRequest or until a security incident is detected related with that AccessRequest. In the former, the probability would go down to 0% and in the later it would raise to 100% according to the previous formula.

### Improved Metric

In order to devise an improved initial threat metric, we have taken as a base the initial threat metric explained previously, and from here, we have combined its basic formula with the trust level of the user making the Access Request in order to obtain a more accurate estimation on whether the probability of the threat happening is high enough to deny the access request or low enough to allow it.

Initially, all the threats are assigned a 0.5 probability as in the initial threat metric, as we don't have previous historic information about that given threat.

By combining the probability of the threat itself with the trust level of the user, we weight in the likelihood of the user capability of taking good decisions, thus softening the restrictivity of the initial threat metric. The improved threat metric can be seen in the following formula.

![Improved metric](https://github.com/jmseigneur/opprim-sim/blob/master/Muses%20Sim/images/improvedmetric.png)

The aim of this metric is to allow users with high trust levels to slightly take higher risks, as they are more likely to have been involved in requests without security incidents detected and thus more reliable to take wiser decisions. 

## Decision Metric

After the threats linked to a given access request are created and their probabilities are updated, the costs of the potential threats are balanced with the benefits of the opportunity according to the defined risk policy.

Depending on this balance and the risk policy, four main types of decision are possible as the outcome of the decision computation:

* **Granted**: in this case, the user may not even have to be disturbed by a risk communication message saying that access has been granted, i.e., just being able to access the asset as usually.
* **Strong deny**: in this case, the user sees a message that in this situation, she cannot access the requested asset and no risk treatment is possible to change that decision. The sequence of steps would end at this point.
* **Maybe**: Access to the asset may be granted if risk treatments are applied. In this case, one or more possible risk treatments are displayed to the user as part of the risk communication. If the user successfully applies the
risk treatments, then she may have access to her requested assets.
* **On your own risk**: The decision corresponds to the usual case when a user is warned but she can add an exception
and still access the asset. The risk communication of such a decision contains a list of detailed risks explaining to the user that she might decide to access the assets but that a number of detailed risks remain.