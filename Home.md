# Caltrain Clipper Card Turnstile Reader
### Goal
The Caltrain Clipper Card is a realoadable fare payment card that provides riders with a convenient to maanage their commuting payments, while participating in loyalty and other discounted fare benefits
(see [Caltrain Clipper]).

For the purposes of this exercise we will pretend that we are asked by Caltrain to develop the logic that might reside on a turnstile that is equipped to read the clipper card.

A turnstile is a commonly used automated gate where travelers must insert a ticket before entering the transit system or exiting.

![turnstyle](http://www.secamcctv.co.rs/images/turnstile_bar_st.jpg "typical turnstile")

### Main Requirement
##### Require card to enter
  - record station of entry

##### Require to exit
  - record station of exit.

##### Collect Payment
  - compute the fare based on number of zones travelled.
  - deduct amount.
  
### Additional Requirements
- can't create card with a negative ticket.
- card balance can't be negative.
- can't withdraw from card - only recharge.
- card can only be used by one rider at a time.
- can't use card to exit if it wasn't used to enter the system.
- can't use card to enter if it is empty, ask rider to recharge the card.
- can't exit if the card doesn't have enough balance to pay for the fare.

### Assumptions
To simplify the exerice, we will make the following assumptions:
- payment machines to recharge the card are avialable both inside and outside the travel system.
- the rate is $1.25 per zone traveled. Travelling between two stations in the same zone is defined as travelling 1 zone. Traveling between 2 adjacent zones counts as 2 zones, etc.
- there are 4 zones in the system called: zone1, zone2, zone3, zone4
- Our system is composed of the following 6 stations by zone
  - zone1: san francisco
  - zone2: redwood city, palo alto
  - zone3: mountain view, sunnyvale
  - zone4: san jose

### Implementation Assignment
Implement and test the logic that might be run on the turnstile to support the use cases explained above. The goal of the execrise is to assess your critical thinking skills and S/W development maturity. You should use tools you are comfortable using. Discuss and share your thought process. Let us know what things you think about as you code or create tests.

Having said that, you are responsible for:
 - implementing logic to successfully supports the requirements mentioned above
 - testing the logic to verify that the implementation is correct
 - assessing whether the work is complete, and if not, being able ot clearly articulate what is left to do

[Caltrain Clipper]:http://www.caltrain.com/fares/howtobuy/clipper.html
