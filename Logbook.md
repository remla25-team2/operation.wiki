- A1: 
     - [ ] Sensible Use Case
     - [ ] The deployment contains an example of a Docker secret.
     - [X] Fix problems with new Lib version and updated releases.yml
- A2:
    - [ ] Sufficient: "The VMs are provisioned with Ansible and the provisioning finishes within a maximum of 5 minutes." I am getting stuck here (marvin)
    -  [X] Excellent: Vagrant generates a valid inventory.cfg for Ansible that contains all (and only) the active nodes. Now it uses extra_vars essentially the same thing but I think we need to do it in a .cfg  (Marvin) PR(23)
    -  [ ] Overall code could be improved in code quality (work in progress) (Marvin) 
    - [ ] "The in-class exercises of the Kubernetes and Istio lectures can be deployed and are functional."
- A3: 
    -  [ ] Excellent - All VMs mount the same shared VirtualBox folder as /mnt/shared into the VM. The `Vagrantfile` has `config.vm.synced_folder ".", "/vagrant", disabled: true PR(24)
    -  [X] Good: The dashboard employs variable timeframe selectors to parameterize the queries. Currently just  default timeframe (-1h) so not variable. 
    -  [ ] Counter Metric
    -  [ ] Pre Deployed secrets and use through env variables for email auth
- A4:
    -  [ ] ML test score methodology optimization according to lecture (Marvin)
    -  [ ] Continous training
    -  [ ] dvc I am not sure what is still left
- A5:
    -  [ ] The versions of model-service and app are consistent and sticky sessions (work in in pull request 19 operation) (Marvin)
    -  [ ] Excellent The documentation explains the decision process for accepting or rejecting the experiment in details,
ie.g., which criteria is used and how the available dashboard supports the decision
    -  [ ] Continous-experimentation.md (Marvin .. <- Ill be writing a bit here, in regards to the metrics - Angelos
    -  [ ] extension.md (Akshay)

Overall: 
  -  [ ] Add more documentation
  -  [ ] Implement experiment and sensible use case adjust frontend (Marvin ..
  -  [ ] Clean up a bit
  -  [ ] Prepare presentation/demo 