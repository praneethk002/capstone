# capstone-proj
All Capstone Proj implementation
If you're executing them, do it in the order mentioned of files, any corrections just ask off
The ones without numberings are the files we haven't implemented yet, mainly experimental 
oh yeah all of this is in rehan branch, anything you wanna implement henceforward do it on a branch under your name, we can do a pr after
this is also in no way a scalable system, as you can see its not in a scripting language and is just in .ipynb files, so we need to do that


Basic Gist:
We downloading data from yahoo finance for now(2), just for ease and then filtering them out(3)
4 and 5 take in various factors like volatility, momentum etc and then reduce them to four features(if im not wrong)
6 splits data into training and testing sets
7 creates the two comparable models - equal weight, where all stocks have same weightage, and sharpe, that gives weights according to the optimal backtested sharpe ratios(i think 0-1 is a good range, correct me here)
8 goes ahead and creates the three RL models - a2c, ppo and ddpg and creates portfolios accordingly
