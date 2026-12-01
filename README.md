Since I couldn't get the HTML required to answer the questions on the website due to illness, I'll do it here instead.

Link to the chat page: https://school.krispy.fi/viikko5
Link to the assignment webpage (not really useful tbh): https://school.krispy.fi/assignments/week5.html

The request path works as follows: User accesses the webpage, causing the user's browser to send a request to Nginx (using the IP address of the server, which in this case with a custom domain, the browser gets from the DNS provider). Nginx then, based on the request URI, directs that connection to the Python app running on the server, which then makes calls to the LLM and/or database as necessary, and returns that information to the user's browser session.

The GitHub Actions pipeline: On a pull request, or a push to the main branch, the GitHub Action is run; It installs dependencies, runs ruff check and pytest, and tests the syntax of shell scripts. Then, it deploys onto the server using the repository's SSH and host secrets. It uses rsync to copy the code onto the server into /opt/chatapp/app/, excluding unnecessary files (ie. .git, .github, etc). It then uses SSH to run the deployment script on the server, checks that the files are reachable, that the memory and CPU are all good and that the GitHub machine's memory and CPU are good.
