# CS548 Assignment1_csd4175

# Exercise 1

## 1.1 Pulling the image

Command used:
`docker pull nginx`

## 1.2 Running the container

Command used:
`docker run -d -p 8080:80 --name my-nginx nginx`

**Screenshot:**
![Docker Run Output](ass1.1_commands.png)

## 1.3 Listing containers

Command used: `docker ps`
Output:
9d6b7cd5cb2d0f8048fb44a13d3e5992852e3418c0d51e21ff9de7875ac3eb43

Explanation:
The command returned the full Container ID because I used the `-d` flag to run it in detached mode.
I verified it works by visiting http://localhost:8080 in my browser.

**Screenshot:**
![Docker Run Output](ass1.1_results.png)

## 1.4 Cleanup

Commands used:
`docker stop my-nginx`
`docker rm my-nginx`
