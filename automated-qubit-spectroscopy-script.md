First, we should come up with a basic set to test the features. This just means checking that any variable is outside of the expected range, and given a set of things gone wrong can update controls and decide how to continue.

These will be necessary for debugging during the first major section of implementation. Are we properly modelling the system and measuring the right things in qutip? Does changing variables have the expected outcomes? Start with everything in the same relative scope before moving the qutip simulation code into its own `Experiment` class. With easier parametric control over the `Experiment`, start developing the script which observes (data fitting analysis) and outputs its prediction of the model. The set of decision to decide if the data is within an accepted range then to build a new `Experiment` for better data will go in a `Scientist` Object. The `Experiment` and `Scientist` will both compatible with `ManualExperiment` and `ManualScientist` to override the simulated enviroment with real lab data.

Second, after the `Scientist`  can make the right decisions for the unit tests, we should try to introduce more complicated scenarios. What sort of additional data should we try to learn other from the measurement? Here the `Scientist` should try to do something intelligent. This brings me my suggestion of using **Counter Factual Regret Minimization**, as a pattern for implementing reinforcement learning. I imagine at first, we would have been able to just hardcode decision rules to do everything above. A set of if statements that check for every type of error we coded in. Instead, to do some intelligent in face of an unknown on real data, we need a much more thought out approach. 

Using reinforcement learning is effective for rewarding desired behaviors and punishing undesired ones. Our code needs to take action and make decisions, act on them to produce another input. Our agent's environment is the set of all data collected thus far. These are evidence that our task is suited for a reinforcement agent. In the unit tests, we will add random noise, but if we simulated more realistic sources of noise than our model acts as a better adversary during its training. 

Got this idea from here.
https://www.youtube.com/watch?v=2oHH4aClJQs&t=900s

Here is a nice looking reference:
https://www.ma.imperial.ac.uk/~dturaev/neller-lanctot.pdf
