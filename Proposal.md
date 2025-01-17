## Technical Approach
This project uses React and Next.js for the client side, allowing us to create a responsive, modern web application with server-side rendering and SEO optimization. The back end is built with Flask, chosen for its simplicity and flexibility. Both front and back ends are designed to work together through a clear API structure, ensuring smooth data flow and user interactions.

Deployment is automated through GitHub Actions. Pushing changes to the main branch triggers a pipeline that runs tests, builds the application, and deploys it to the UCD-provided virtual machine. Flask runs behind a WSGI server like Gunicorn, and Nginx handles reverse proxying to route traffic effectively.

Testing involves both unit and integration tests. Jest and React Testing Library handle front-end unit tests, while pytest and unittest cover the back end. Integration tests are performed with tools like Cypress, simulating user scenarios end-to-end. CI/CD processes ensure that all tests are run before deployment. Code coverage and performance metrics, such as API response times, are tracked to maintain application quality and reliability.
