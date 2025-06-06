Target audience: software developers

----

The Personalization Tool exploits the outputs of Training and Inference tools to provide personalization of XR scenarios to the users interacting with them. Utilizing the user’s predicted emotions as the output of the Training and Inference domain, together with contextual information, e.g., a user and activity difficulty (challenge) levels, the personalization tool provides personalized suggestions on the recommended activity level for the user in educational XR applications.

The Personalization Tool exploits the Publisher/Subscriber messaging protocol implemented using [Redis](https://redis.io/docs/interact/pubsub/) to provide asynchronous, real-time communication between the Personalization Tool, Inference domain and an XR educational software implemented using Unity. 

![Personalization-tool](https://github.com/XR2Learn/.github/assets/309744/543cf75b-6e9c-459e-a85a-7e4bcae1c36c)

