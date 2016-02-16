
###Option 1 - Automated install from repository

1. Navigate to Apps -> Repositories on your Boxee
1. Click the + button on the top right to add the PlexforBoxee repository - http://grantmcwilliams.com/plexforboxee
1. Browse the PlexforBoxee repository and add the Plexee App (a reboot may be necessary to see updates)

###Option 2 - Manual install from repository

1. Get root access to your Boxee via Boxee+hacks - http://boxeed.in/
1. Download PlexforBoxee from http://grantmcwilliams.com/plexforboxee/download/plexee.plexforboxee-latest.zip
1. Extract the zip file into /data/.boxee/UserData/apps on the Boxee


###Option 3 - Self signed manual install

If you have a closed device - then you'll need to get a developers certificate for your device.

1. Login to your boxee account at http://www.boxee.tv
1. Go to the Developer section and follow the process to get a certificate
1. Create a folder in the root of a usb stick/drive named BoxeeApps
1. Copy the developer certificate into the folder named BoxeeApps 
1. Copy the plexee.plexforboxee folder into the folder named BoxeeApps 
1. Edit the BoxeeApps/plexee.plexforboxee/descriptor.xml file and add <test-app>true</test-app>
1. On the Boxee remove the old plexee app using the gui
1. Attach the usb stick/drive to the Boxee device - the plexee application should now be available under Favourites in Apps