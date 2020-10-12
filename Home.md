## Simple command for easier references

### To disable GUI on boot:
_sudo systemctl set-default multi-user.target_

### To enable GUI again issue the command:
_sudo systemctl set-default graphical.target_

### To start Gnome session on a system without a current GUI just execute:
_sudo systemctl start gdm3.service_
