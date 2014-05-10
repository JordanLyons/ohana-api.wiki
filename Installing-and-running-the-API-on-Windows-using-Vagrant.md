On Windows machines, using Vagrant to build a development environment avoids any Windows-specific problems that can appear during installation & building. 

1. **Install Vagrant**, which can be [downloaded]((http://www.vagrantup.com/downloads.html) from the Vagrant site, which also provides [step-by-step installation instructions](http://docs.vagrantup.com/v2/getting-started/index.html). 

2. **Build the VM** 

 In the directory you want to work in, enter the following:

 ```
 host $ git clone https://github.com/codeforamerica/ohana-api-dev-box.git
 host $ cd ohana-api-dev-box
 host $ vagrant up
 ```

 After the installation has finished, you can access the virtual machine Vagrant set up with

 ```
 host $ vagrant ssh
 Welcome to Ubuntu 12.04 LTS (GNU/Linux 3.2.0-23-generic-pae i686)
 ...
 vagrant@ohana-api-dev-box:~$
 ```

 Alternatively, you can use an ssh client such as Putty, with the following parameters:

 ```
 Host: 127.0.0.1
 Port: 2222
 Username: vagrant
 Password: vagrant
 ```

3. **Setup the Project** following the [instructions](https://github.com/codeforamerica/ohana-api-dev-box#set-up-the-project) in the `ohana-api-dev-box` repo, with the following adjustments:

 **If you run into errors containing the string "^M":**

  Windows uses different line endings than Unix, which will be a problem when you try to run `script/bootstrap`. One easy way to fix this is to open the offending files (`script/bootstrap`,`script/setup_db`, `script_tire`, `script_users`) in Sublime Text 2. For each file, select Line Endings > Unix from the "View" drop-down menu, which will change the line endings to Unix line endings.
