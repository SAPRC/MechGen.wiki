# Guide for Installing and Running MechGen on UNIX or Linux

This guide explains how to install, configure, and run the MechGen database on **UNIX or Linux** using the provided automation script `install_moo.sh`.

## Step 1: Get the MechGen database and Unix build package

   Clone or download the repository containing:

   - `src/MechGen.db` (the MechGen database)

   - `unix/` (Unix/Linux build script and LambdaMOO source package)


## Step 2: Install Telnet

   Install telnet (required for connecting to MechGen):

   ```bash
   sudo apt-get install telnet        # Debian/Ubuntu
   # or
   sudo yum install telnet            # RedHat/CentOS/Fedora
   ```

## Step 3: Build the LambdaMOO server with FUP support

   From inside the `unix/` folder:

   ```bash
   chmod +x install_moo.sh
   ./install_moo.sh
   ```

   The script will:

   - Check if `telnet` is installed

   - Extract and build `LambdaMOO` (with FUP support)

   - Update FUP configuration and create the required `files/Users` directory (where MechGen output files will be saved)  

## Step 4: Launch the MechGen database

   ```bash
   nohup ./MOO-1.8.1_wFUP/moo ../src/MechGen.db [out_database.db] [port_number] > [log_file] 2>&1 &
   ```

   - `nohup` keeps the server running after you log out or close the terminal.
 
   - Replace `[out_database.db]` with the name for the output database (e.g., `out_MechGen.db`).

   - Replace `[port_number]` with any open port number (default: `7777` if omitted).

   - Replace `[log_file]` with a file name for log output (e.g., `log`).

   Example:

   ```
   nohup ./MOO-1.8.1_wFUP/moo ../src/MechGen.db out_MechGen.db 7777 > log 2>&1 &
   ```

## Step 5: Connect to MechGen via Telnet

  Connect to MechGen using:

  ```bash
  telnet localhost [port_number]  # Use the port number specified or `7777` if you used the default.
  ```

  ### First-Time Setup

  On your first login, connect using the admin account `owner`.  
  This step sets the passwords for both the `owner` (admin) account and the `mechgen` (primary user) account.

  ```bash
  telnet localhost [port_number]
  connect owner
  ```

  Follow the on-screen prompts to set your password and confirm the configuration:

  ```text
  [your_password]   # Set your password
  yes               # Confirm configuration
  ```

  After setup is complete, the system will log you out automatically.

  **Important!** You will **NOT** be able to access the MechGen database unless the owner account has been configured.

  ### Normal Login

   After initial configuration, log back in:

   ```text
   telnet localhost [port_number]
   connect mechgen [your_password]
   ```

   You can now use MechGen. See the [complete user manual](https://mechgen.cert.ucr.edu/MechGenMan.pdf) for more details.


## Step 6: Close the connection to MechGen

  The recommended way to stop the server is from inside the database:
  ```text
  @shutdown
  ```
  This shuts down the server gracefully within 2 minutes.

  If you cannot log in and need to stop it immediately, you can kill the process from the shell:

  ```bash
  lsof -i :[port_number]    # Find the process using the port
  kill [PID]                # Replace [PID] with the process ID
  ```

