
###  Voting System
1. Download the latest version **[here](https://github.com/EydeeChan/Voting-System/releases)**.
2. Download the latest version of XAMPP **[here](https://www.apachefriends.org/download.html)**.
3. Once the software bundle has been downloaded, you can start the installation by double-clicking on the file with the ending .exe.
4. Since an active antivirus program can negatively affect the installation process, it’s recommended to temporarily pause any antivirus software until all XAMPP components have successfully been installed.
5. User Account Control (UAC) can interfere with the XAMPP installation because it limits writing access to the C: drive, so we recommend you deactivate this too for the duration of the installation process. To find out how to turn off your UAC, head to the Microsoft Windows support pages.
6. After you’ve opened the .exe file (after deactivating your antivirus program(s) and take note of the User Account Control, the start screen of the XAMPP setup wizard should appear automatically. Click on ‘Next’ to configure the installation settings.
7. Under ‘Select Components’, you have the option to exclude individual components of the XAMPP software bundle from the installation. But for a full local test server, we recommend you install using the standard setup and all available components. After making your choice, click ‘Next’.
8. In this next step, you have the chance to choose where you’d like the XAMPP software packet to be installed. If you opt for the standard setup, then a folder with the name XAMPP will be created under C:\ for you. After you’ve chosen a location, click ‘Next’.
9. Once all the aforementioned preferences have been decided, click to start the installation. The setup wizard will unpack and install the selected components and save them to the designated directory. This process can take several minutes in total. You can follow the progress of this installation by keeping an eye on the green loading bar in the middle of the screen.
10. Your Firewall may interrupt the installation process to block some components of the XAMPP. Use the corresponding check box to enable communication between the Apache server and your private network or work network. Remember that making your XAMPP server available for public networks isn’t recommended. 
11. Once all the components are unpacked and installed, you can close the setup wizard by clicking on ‘Finish’. Click to tick the corresponding check box and open the XAMPP Control Panel once the installation process is finished.
12. Run as administrator the XAMPP control panel.
13. Stop all the running XAMPP components by clicking the "Stop" button next to each component.
14. Click the "Service" button next to apache and mysql to install it as a service. Click "Yes" when prompted to confirm. This will install the corresponding service and set it to start automatically on boot.
15. Reboot your system and the selected components should start automatically.
16. Extract the Voting-System-1.0.zip that you have download.
17. Copy the extracted folder to C:\xampp\htdocs
18. Go to http://localhost/phpmyadmin.
19. Create database name votingsystem.
20. Click the import choose file locate your extracted folder then go to database folder and click votingsystem.sql then open. 
21. Click the go button in the lower right.
22. Go to http://localhost/Voting-System/admin login the credentials.