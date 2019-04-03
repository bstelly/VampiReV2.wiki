# **Sound Lerp System**

## **Sound Lerp System description:**

The basic rundown on how the system is supposed to be implemented is that when a object that has been deemed a throwable object hits the ground. The throwable objects collider will expand imitating the effect of a sound wave being sent out after a sound is made. Once the collider of the throwable reaches maximum size the collider will stop expanding and anything that gets caught inside of the area of the collider that has been deemed a sound listener will tell the debug log. The amount of time the collider of the throwable will expand is currently set to 5 seconds.

## **Scripts needed to set up lerp system by name:**

LerpBehaviour.cs

TriggerLerp.cs

## **Tags that are needed to use system correctly:**

*Throwable*

*Ground*

## **Instructions to setting up my Lerp system:**

1.    First thing you'll need is a bottom plane that will be used as      the ground that has the exact tag of *Ground* .

2.     The second thing you'll need to do is make sure that your     ground plane has the following components:
A.     A box collider  with the is Trigger option checked off.

3.     The third thing you need is a second game object that will be used as the throwable.

4.     After determing the throwable object you need to assign the choosen object with this exact tag *Throwable*.

5.     Make sure the object you have choosen to be the throwable has the following components attached to it.
A.     A sphere collider with the is Trigger option checked off.

B.     The script name LerpBehaviour
       with this component do the following uncheck the check box right to the side of the component name this will make 
       it so that when the scenc starts the throwables collider is not automatically lerping.
C.     Then you want to make sure the horzontal slider that this component has is all the way to left or that the text box 
       to the left of the slider reads *0*.
D.     Then you to assign the throwable's sphere collider to the Throwable Obj Collider feild.
