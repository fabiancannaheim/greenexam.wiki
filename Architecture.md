# Backend

For the backend, we've strategically chosen an architecture that emphasizes modularity, scalability, and best practices.

Firstly, the adoption of the MVC (Model-View-Controller) pattern isn't merely by convention. By segregating routes, controllers, and models, we ensure a clear separation of concerns, fostering code maintainability. This separation allows our routes to remain lean, focusing solely on endpoint declarations, while our controllers handle business logic efficiently, interacting with models that represent and manage data structures and that allow to easily replace database technologies if necessary.

Validators play a critical role in our setup. While it's common to validate data, we've taken it a step further by abstracting common validation logic into a base validator. This ensures consistent application of validation rules across various routes and data inputs.

A notable aspect of our design is the choice of a more functional approach instead of OOP embrasing JavaScript's inherent language nature. By emphasizing stateless logic and immutability, we've achieved a codebase that's both predictable and easier to test. Our base entities (controllers, routers, validators) are not mere templates but act as a foundation. Specific functionalities are layered atop these bases, ensuring flexibility without compromising the core functionality.

Middleware has been judiciously utilized in our project. It acts as a gatekeeper, efficiently processing requests and responses, ensuring our application's resilience and security.

To address the project's operational aspects, the init.sql file stands out, ensuring that the database can be consistently reinitialized to a known state. This uniformity is vital for both development and deployment, eliminating discrepancies across environments.

Environment configuration, a critical aspect of modern web projects, is managed via the .env file. However, mindful of security and collaboration, we've also provided an .env.example file. This structure ensures that while sensitive information remains protected, collaborators have a clear template to set up their environment.

Our choice of Jasmine for testing isn't merely a nod to its popularity. Jasmine's behavior-driven development framework aligns perfectly with our functional approach, allowing for clear, descriptive tests that validate our application's behavior.

The inclusion of reset_and_test.sh and its integration into package.json underscores our commitment to automation. By streamlining the testing process and database resets, we're not only ensuring consistency but also facilitating a frictionless developer experience.

Lastly, our dual authentication mechanism, encompassing both sessions and tokens, is a nod to forward-thinking. While sessions cater to our current needs, the token infrastructure is in place, ensuring that as the project evolves, we can seamlessly transition or even run hybrid authentication mechanisms.

In conclusion, our architecture isn't merely a patchwork of best practices but a carefully curated ensemble, ensuring that the project remains robust, adaptable, and a testament to modern web development paradigms.



# Frontend