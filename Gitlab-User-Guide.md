# Overview

This guide explains how to navigate and use the local GitLab instance set up for Aether-Team. It covers accessing different projects within subgroups, understanding project structures, and configuring your SSH key for secure interaction with GitLab.

# 1. Accessing Aether-Team Projects

### Main Group: Aether-Team

The Aether-Team group is the central hub containing subgroups for various services. Users can access projects within these subgroups based on their permissions.

### Subgroups:

- WEB3
- ADMINSYS
- CYBER
- BACK
- DEVOPS
- AI
- IOT
- DATA
- SCRAPING
- FRONT-JV

### Public Projects:

Some projects, such as Documentation, are public and accessible to all registered users. Navigate to the Aether-Team group to find these projects.

# 2. Navigating GitLab

Viewing Projects:

Log in to the [GitLab instance](https://gitlab.aether-engine.fr).

Navigate to the Aether-Team group from the main dashboard.

Click on the desired subgroup (e.g., AI, FRONTEND) to see a list of associated projects.

Select the project you want to view or contribute to.

Accessing Other Projects:

Users can access different subgroup projects based on their assigned roles. If you need additional permissions, contact your group leader.

# 3. Setting Up Your SSH Key for GitLab

To interact with GitLab using Git commands, you need to set up your SSH key for secure access.

You can follow the official GitLab documentation [here](https://docs.gitlab.com/17.5/ee/user/ssh.html)

### Steps to Set Up Your SSH Key:

Check for Existing SSH Keys:
Open your terminal and run:

```sh
ls -al ~/.ssh
```

This command lists the files in your .ssh directory to check if you have existing SSH keys.

Generate a New SSH Key (if needed):
If you don't have an existing SSH key or want to create a new one, use:

```sh
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

Press Enter to save the key to the default location and optionally add a passphrase for extra security.

Add Your SSH Key to the SSH Agent:
Start the SSH agent and add your key:

```sh
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
```

Copy Your SSH Key:
Copy the SSH public key to your clipboard:

```sh
cat ~/.ssh/id_rsa.pub
```

Copy the output.

### Add the SSH Key to GitLab:

Go to User Settings in GitLab.

Navigate to SSH Keys.

Click add new key.

Paste your SSH public key into the Key field.

Optionally set an Expiration Date.

Validate.

### Verifying Your SSH Connection:

Run the following command to test your connection:

```sh
ssh -T git@your-gitlab-instance
```

You should see a message confirming successful authentication.

# Conclusion

With your SSH key configured, you can now clone, push, and pull projects securely. Explore the subgroups and contribute to your team’s projects with ease. For more details or issues, refer to the Documentation project or contact your group leader.

