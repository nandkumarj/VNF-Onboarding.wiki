# Pre-requisites:
  1.  System/VM with Ubuntu 16.04 
  2.  nodejs (4.8.7 – preferred) and npm (5.6.0 – preferred) are installed on the Ubuntu machine


# VNF Onboarding Tool Installation Steps


## A. Download latest code base
     1. On a Linux system make a directory
            e.g. mkdir vnf_onboardding
     2. Navigate to that directory
     3. Execute command ‘git init’
     4. Execute command "git clone https://github.com/vanlittle/UploadBlueprints.git"
     5. Change directory to "VNF-Onboarding/" . Latest code should be available in "Gen\ 3"
     6. Copy "Gen\ 3" contents to a directory where application will be deployed.

## B. Run “npm install” from “mwc-nfv-hackathon/wizard”
     In case of problems you can try:
	  `nodejs node_modules/node-sass/scripts/install.js`
	  `npm rebuild node-sass`
     In case , “npm install” fails with error
     “ npm ERR! No compatible version found: gulp@4.0.0-alpha.2 “
      Change gulp version in “mwc-nfv-hackathon/wizard/package.json” to 4.0.0

 
## C. Install Postgresql Database

      1. sudo apt-get update
      2. sudo apt-get install postgresql postgresql-contrib
	 
## D. Configure Database settings
      1.Access a Postgres prompt
         $ sudo -u postgres psql postgres

                
       2.Change Password for "postgres" user
          postgres=# \password
          Enter new password:
          Enter it again:
          postgres=#
                
## E. Update username and password in the “database.ini” file located at ‘mwc-nfv-hackathon/backend/
         [postgresql]
         host=localhost
         dbname=postgres
         user=
         password=
         [vnf_onboarding]
         dbname=vnf_onboarding_tool_db
         host=localhost
         user=
         password=
         [Details]
         table=vnf_onboarding_tool_users 
           if “user” in [vnf_onboarding] section different than default postgres user then user needs to 
	    be created manually

## F. Install Python requirements
    **Install requirements**

      pip install -r mwc-nfv-hackathon/req.txt
               

## G. Start Application 

   1. chmod +x  "mwc-nfv-hackathon/run_wizard.sh"
   2. sudo ./run_wizard.sh

   Alternative method to deploy the application that is useful for developers

## A. Start each component separately
    ### Backend
	
	**Run service**

	  `python backend.py`

	**Test backend call**

	  `curl -X POST http://localhost:5000/generate --header "Content-Type: application/json" -d '{"Kishor": 
           "blueprints", "params": {"env_type": "OpenStack", "disk_size": "", "nic2_name": "nic2", "image_id": "993b6748-
            f50f-40c6-86ba-071906865d52", "memory": "", "nic1_name": "nic1", "nic3_name": "nic3", "nic4_name": "nic4", 
            "flavor_id": "8e6069a3-d8c6-4741-8e0d-6373b2ca38cc","scripts": {"create": create.sh}, 
            "vnf_name": "Fortigate", "vnf_description": "Fortigate description", "cpu": ""}}' > out.zip`

	### Frontend

	`cd wizard`

	**Install requiremens**

	 You need to have npm and nodejs installed on your computer.

	**Install packages**

	  `npm install`

	  In case of problems you can try:

	  `nodejs node_modules/node-sass/scripts/install.js`

	  `npm rebuild node-sass`

	**Run the wizard**

	  `npm run serve`

	  Wizard is ready on `http://localhost:3000/`


