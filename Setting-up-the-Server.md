Setting up the Server
=====================

Jeff Law - jlaw@childhooddiseases.org

## Cron Jobs
Cron jobs are jobs that are run at a specific time, day, week, or month automatically by the server. We use them to automatically run the QC scripts on new samples/runs that are pushed to the analysis server.

To setup the cron job, open the cron file in a text editor `sudo vim /etc/crontab` and add the following line to the list of commands to be run:

```bash
# min hr dom month dow user  command
00  19   * * *   ionadmin    /path/to/tri_driver.py
```

This will set the script tri_driver.py to be run every day at 19:00 or 7:00pm. Other options can be added to tri_driver.py as the user pleases. For more information about cron, start [here](http://www.unixgeeks.org/security/newbie/unix/cron-1.html). If you have automated emails setup, you should receive an email from the server with the output of tri_driver.py

## Automated Emails
I used [this site](http://www.howtogeek.com/51819/how-to-setup-email-alerts-on-linux-using-gmail) to help me set up emails.

To install the ssmtp (Simple S.M.T.P) package, use the following command:

```sudo aptitude install ssmtp```

Then edit the configuration file:

```sudo vim /etc/ssmtp/ssmtp.conf```

Adjust and add as necessary the  following parameters:

```root=username@gmail.com```

Change it from postmaster to the machines admin’s Email.

```mailhub=smtp.gmail.com:587```

Your mail server in our case this is Gmail so we have to specify the port as 587, for regular SMTP servers this is usually not necessary.

```hostname=username@gmail.com```

Usually the name of the machine is automatically filled by the package setup, if the machine has a mailbox this should be fine, but if it doesn’t or the name is not the same as the mailbox adjust accordingly.

```UseSTARTTLS=YES```

Enable TLS for secure session communication.

```AuthUser=username```

The username of the sending mailbox.

```AuthPass=password```

The password of the sending mailbox..

```FromLineOverride=yes```

Sends the hostname instead of root[root@hostname.FQDN].

And you're done!

*Confirming setup*
Lets test that our ssmtp setup was correct by sending an Email:

`echo "Test message from Linux server using ssmtp" | ssmtp -vvv your-email@some-domain.com`