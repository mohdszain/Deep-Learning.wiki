**Author:**
Shajeeuddin Zain Mohammed

**Objective:**
Design a simple cart pole and mountain car game without using Deep Q Networks.

**Demo:**
CartPOle without DQN;
 
![](https://github.com/mohdszain/Deep-Learning/blob/master/ICP-7/Cartpole1.png)

Here the cartpole is being utilized.

![](https://github.com/mohdszain/Deep-Learning/blob/master/ICP-7/Cartpole2.png)

Cartpole failure as it is falling down from the screen.

![](https://github.com/mohdszain/Deep-Learning/blob/master/ICP-7/cartpole3.JPG)

Here you can see that the values are not stable they are drastically changing.


Mountain Car without DQN;

![](https://github.com/mohdszain/Deep-Learning/blob/master/ICP-7/mountaincar1.JPG)

This is the demo of the mountain car with no DQN.

![](https://github.com/mohdszain/Deep-Learning/blob/master/ICP-7/mountaincar2.JPG)

Here the results are pretty bad as all the values of sample and the rewards are negative.

**Conclusion:**

Since the values we get for cartpole and mountaincar are negative for both the sample and rewards, this models can't be controlled well and it fails many times. It is easier to control with DQN and it never fails.

**Reference:**

**GYM tutorils:** https://gym.openai.com/docs/