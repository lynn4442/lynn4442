# Lynn Youssef

I build things close to the metal and then put them in the cloud: shells, servers and renderers in C/C++, distributed-systems simulations in Java, and containerised or AWS-hosted apps on top.

## Systems (C / C++)

- **[ft_irc_server](https://github.com/lynn4442/ft_irc_server)**: IRC server in C++98. A single `poll()` event loop, no threads, no forks. Handles registration, channels, operator commands, `+i +t +k +l +o` modes, and TCP messages that arrive split across packets.
- **[minishell](https://github.com/lynn4442/minishell)**: a small Unix shell in C. Runs commands and manages environment variables.
- **[miniRT](https://github.com/lynn4442/miniRT)**: ray tracer in C with ambient and diffuse lighting.
- **[SO_LONGGG](https://github.com/lynn4442/SO_LONGGG)**: 2D game built on the MLX graphics library.
- **[CPPS](https://github.com/lynn4442/CPPS)**: a progressive C++ curriculum, from classes and memory management through inheritance, polymorphism, templates and the STL.

## Distributed systems (Java)

- **[replication_system](https://github.com/lynn4442/replication_system)**: leader-based replication inspired by Raft. One leader and four followers talk over sockets, and a write commits on majority ACK or is rolled back. An extended version replicates a log and retries.
- **[load_balancing_simulation](https://github.com/lynn4442/load_balancing_simulation)**: a load balancer with round-robin, random and least-connections routing. Also covers health checks, failure and recovery, auto-scaling, and hash-based routing.

## Infrastructure & cloud

- **[inception](https://github.com/lynn4442/inception)**: WordPress behind Nginx (HTTPS), with PHP-FPM and MariaDB, each in its own Alpine container. Setup is automated and storage is persistent.
- **[DNA_mutation_simulator_aws](https://github.com/lynn4442/DNA_mutation_simulator_aws)**: Flask app that shows how point mutations, insertions and deletions change transcription and protein synthesis. Deployed to AWS Elastic Beanstalk. It started as a [Python CLI](https://github.com/lynn4442/DNA_MUTATION_SIMULATOR).
- **[news_sender](https://github.com/lynn4442/news_sender)**: a scheduled Python job that pulls tech and geopolitics headlines from Google News RSS every morning and emails a digest.

## Web apps

- **[InfraTrack](https://github.com/lynn4442/InfraTrack)**: IT infrastructure management (assets, technicians, incidents). Built with Angular, Django and MongoDB, with JWT auth.
- **[PLANTOPIA](https://github.com/lynn4442/PLANTOPIA)**: online plant shop built with React, Node/Express and MySQL.

## Tools I've actually shipped with

C, C++98, Java, Python, JavaScript/TypeScript · Docker, Nginx, MariaDB, MySQL, MongoDB · AWS (Elastic Beanstalk), Flask, Django, Angular, React, Express
