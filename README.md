# Three body simulation: from one API to microservices

A cloud application that simulates three objects, such as stars, moving under each other's gravity.

**Uni coursework (2025)**


https://github.com/user-attachments/assets/fdeb5615-718e-4af1-a8bb-e5e7aeebddba


The project had two stages. I built the first version on my own. The second was a team project with one partner, and
this page covers my part of it.

## What it does

The motion of three bodies has no general exact solution, so a computer has to work it out in small time steps.
Long simulations take a lot of processing power, which made this a good project for learning how to handle heavy work
in the cloud.

- You choose a scenario or enter your own masses, positions and velocities.
- The app calculates where each body goes and shows the positions in a table.
- Guests can run up to 100,000 steps. Users who log in can run more.
- Results for users who log in are saved as a CSV file that they can download.

![The web page, with a scenario and its starting values](images/web-page.png)

![Positions of the three bodies over time](images/results-table.png)

## What I built

**On my own**

- The simulation engine
- The web API, with login, saved runs and CSV export
- A simple web page
- The Docker container, which I ran on an AWS server

**In the team project**

- An API that puts each simulation on a queue and replies straight away
- A worker service that takes jobs from the queue, runs them and saves the results
- A group of worker servers that grows when the queue gets long
- Login through Amazon Cognito
- The web page, with preset scenarios and CSV download
- The API gateway and HTTPS
- Storage for settings and secrets, and the server setup

My partner and I shared the rest of the system, including the cache, the domain name, the queue for failed jobs and
a custom scaling metric. My partner wrote the infrastructure template.

I used ChatGPT for help with the simulation logic, and for much of the worker and server setup code. I designed the
architecture, set up the AWS services listed above, and deployed and debugged the system.

## Technologies

- **Code:** Python, FastAPI, SQLAlchemy, NumPy, JavaScript
- **Data:** SQLite in the first version, then PostgreSQL
- **Cloud:** Docker and AWS (EC2, Auto Scaling, SQS, S3, RDS, Cognito, API Gateway, CloudWatch, Parameter Store,
  Secrets Manager)

## Results

**First version, under heavy load**

- Two simulations of 5 million steps each, run at the same time, took a small server with two virtual CPUs to 100% CPU.

![CPU use reaching 100% during the load test](images/cpu-load.png)

**Team version, scaling with demand**

- I sent 120 test messages to the queue. The alarm was set to go off when more than 50 were waiting.
- The first new worker started launching 10 seconds after the alarm, and the second followed two minutes later,
  measured during the demo.
- Jobs of 5,000 steps took 0.6 to 1.2 seconds each, measured during the demo. This leaves out time spent in the queue.

![Two new workers launching after the alarm](images/scale-out.png)

The 120 messages were not real simulations. They show that scaling starts, not how much work the system can handle.

After the project ended, I found that some starting values gave unrealistic orbits, including the scenario shown above.
They have been corrected.

## Demo video


https://github.com/user-attachments/assets/5162195e-666b-49a4-8e47-4060320f1b5a



## Code

Code available on request for recruitment purposes.
