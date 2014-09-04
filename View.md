## View Menu
The view menu aloows the user to consult the values and status of the different elements used in the OPPRIM simulation tool, as presented in the following figure:

![Muses GUI view menu](https://github.com/jmseigneur/opprim-sim/blob/master/Muses%20Sim/images/opprim-sim-view.png)

1. The trust values option lets the user to consult the trust level value of the different users created for simulation purposes.
2. The assets option presents the assets added to the simulation tool and their corresponding value.
3. The clues and threats table sub-menu presents the user with the different inferred threats after running the simulations, their probability of materializing and both the amount of times they have been inferred for a certain situation and the times they have actually materialized as a bad outcome.
4. Finally, the opportunities option lets the user to check the different opportunities that have been created, both automatically by the asset creation process and manually by the user.

Following we will explain the functionality of all these options in detail.

### Trust Values
![Muses GUI trust values menu](https://github.com/jmseigneur/opprim-sim/blob/master/Muses%20Sim/images/trustvalues.png)

This screen, as shown in the previous figure, shows the trust level value associated to each user in the OPPRIM simulation tool and allows the user to check how the value has evolved over time after simulation.

### View Assets
![Muses GUI view assets menu](https://github.com/jmseigneur/opprim-sim/blob/master/Muses%20Sim/images/viewassets.png)

Here, the user can consult the assets that have been configured and added to the simulation tool, both their name and their economic value.

### Clues and Threats Table
![Muses GUI clues and threats menu](https://github.com/jmseigneur/opprim-sim/blob/master/Muses%20Sim/images/cluesthreattable.png)

As can be seen in the image, this last option allows the user to check all the threats that have been inferred and created after the simulation runs as a result of a particular access request situation, taking into account the user making the request, the asset requested and the particular clues linked to that request. For each particular threat, the probability of it materializing in subsequent requests which present the same combination of clues, user and asset is computed and displayed as a simple computation taking into account both the amount of times that given threat has been present and the times it has actually materialized as a bad outcome.
