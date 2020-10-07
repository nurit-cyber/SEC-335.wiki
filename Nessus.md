# Login

[Web browser page](https://localhost:8834/)

    User: (same as machine)
    Password: (same as machine)

# Create New Scan 

1. Go to Policies - New - Advanced Scan
2. Name your scan 
3. Click on Discovery: 
> Host Discovery: Uncheck "Test the local host" (this means it won't scan the nessus server itself if it is in scop)  
> Port Scanning and Service Discovery: Review options  
4. Click on Assessment and review options 
> default should be OK.  
5. Click on Plugins 
> Disable all of the "Local Security Checks" plugin families (these only work if you can log into the server)  
6. Save the policy

# Perform Scan

1. Go to Scans to create a new scan, and select a User Defined Policy to scan 
2. Add your host-only network as the target
3. Name the scan 
4. Launch the scan (should take 5-10 minutes to run)
