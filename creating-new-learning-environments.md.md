Creating and adding a new environment to MACAD-Gym is easy. 

Among other ways, the easiest way is to create a new environment is to simply copy and replicate an existing environment and change what you want and give it a new name. For example, to create a variation of this
`UrbanSignalIntersection3Car` environment with continuous actions, you can copy [this file](https://github.com/praveen-palanisamy/macad-gym/blob/master/src/macad_gym/envs/intersection/urban_signal_intersection_3c.py), rename it (e.g.: `urban_signal_intersection_3c_continuous.py`) and edit the following line:

[![](https://user-images.githubusercontent.com/4770482/79004653-0c089580-7b0a-11ea-8590-632657a96b96.png)](https://github.com/praveen-palanisamy/macad-gym/blob/d0a2a7544345a1cd9479c9f66fc3ae0f25cccfbd/src/macad_gym/envs/intersection/urban_signal_intersection_3c.py#L20)
and set `"discrete_actions": False`. 
That's it!

You can give this environment a new name (e.g.: `UrbanSignalIntersection3CarContinuous`) by registering this new environment with it's name like the existing discrete environment shown below:

[![](https://user-images.githubusercontent.com/4770482/79004796-5427b800-7b0a-11ea-9edb-47f4cbd4a744.png)](https://github.com/praveen-palanisamy/macad-gym/blob/d0a2a7544345a1cd9479c9f66fc3ae0f25cccfbd/src/macad_gym/envs/__init__.py#L10-L11)

The last step is to add it to the list of available environments here:

[![image](https://user-images.githubusercontent.com/4770482/79004861-6f92c300-7b0a-11ea-92fd-23515bcec74a.png)](https://github.com/praveen-palanisamy/macad-gym/blob/d0a2a7544345a1cd9479c9f66fc3ae0f25cccfbd/src/macad_gym/__init__.py#L21)

You can then just use: `gym.make("UrbanSignalIntersection3CarContinuous-v0")` in your code!
