## Risk Policies

A risk policy will affect the decision computation function for a given access request. A risk policy should specify its name, and a risk threshold value that will be used in the decision function for computation purposes.

Risk policies are used with the access decision computation and will in turn affect its outcome depending on its risk threshold level. By default, there are three predefined policies: take full risk, which always allows the user to access the asset, take medium risk which establishes an average threshold value and take no risk which always denies the access to an asset.

A more complex example of policy introduced by a CSo of a given company could be:

**_"If the cost of the threats introduced by the opportunity is lower than 1000 euros with a probability lower than 5% and the benefit of the opportunity is higher than the potential cost of the threats introduced by the opportunity with a probability higher than 75% then accept if all the rules are also fulfilled"_**