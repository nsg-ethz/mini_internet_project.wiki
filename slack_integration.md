# Slack integration

During the project at ETH Zurich, we also operate a Slack workspace dedicated to our lecture and the mini-Internet project.
We use a couple of Slack integration that improve users' experience. We describe them in this section.

## Connectivity Robot

The script `utils/slack/matrix_notif.py` writes, every day, in a given Slack channel (e.g., the one dedicated to the routing project) the 
connectivity score. The connectivity score is computed from the raw data used to generate the matrix on the website. 
The raw data is accessible in json at this url: `https://your-server-domain/matrix?raw`.

## SSH processes in proxy containers notification

The script `utils/slack/ssh_proxy_notif.sh` checks every hour the number of processes running in each SSH proxy container.
If this number exceeds a threshold (e.g., 75), then a notification is sent to a slack channel dedicated to the TA team.
One TA can thus kill some of the processes running in the SSH proxy container to prevent reaching the maximum number of processes (100).
In case this threshold is reached, accessing the SSH proxy container might be possible anymore (even using the docker commands) and you need
to [restart the container](restart_container).