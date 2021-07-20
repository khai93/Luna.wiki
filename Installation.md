
## Installation
This section covers how to install the Luna registry.

## Cloning it locally
One way to install Luna is to clone the github project locally.
Run this command on your desired directory.

    git clone https://github.com/khai93/Luna.git
After the clone, you can then move into that directory and start configuring.

    cd Luna
## Setup And Configuration
The configuration for Luna is controlled through environment variables.
Create a file named `.env.development` to create a configuration for the development environment or whatever environment you are using. The configurable variables are listed below.

| Name | Description | Required |
| -- | -- | -- | 
| LUNA_PORT | Luna Server Port | false *(default: 4000)* |
| LUNA_AUTH_USERNAME | Registry Auth Username | false *(default: admin)* |
| LUNA_AUTH_PASSWORD | Registry Auth Password | false *(default: none)* |
| NGINX_CONFIG_FILE_PATH | File path to the Nginx config file | true *(if using nginx)* |
| LOAD_BALANCER_TYPE | Load Balancer method to use | false *(default: RoundRobin)* |
| API_GATEWAY_TYPE | Gateway Type, *(**Nginx** or **Luna**)* | false *(default: Luna)* |





