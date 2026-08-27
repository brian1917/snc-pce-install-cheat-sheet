
# Install and Configuration

1. RPM Install
Change the name of `pce.rpm` and `ui.rpm` to the right files.

```
sudo rpm -ivh /tmp/pce.rpm /tmp/ui.rpm
```

2. Run setup script
```
sudo /opt/illumio-pce/illumio-pce-env setup --generate-cert
```

The `--generate-cert` flag creates a self-signed cert. It's recommended to install with a self-signed cert, validate the PCE is operational, and then replace with a customer-signed cert. This ensures any issues after replacing are because of certificate vs. any other configuration issues.
- `pce_fqdn` - the FQDN of the PCE (e.g., illumio-pce.domain.com)
- `login_banner` - click enter to accept blank default
- `service_discovery_fqdn` - click enter to accept default of the same FQDN entered for `pce_fqdn`
- `cluster_public_ips:
    cluster_fqdn:` - enter the IP address of the PCE (i.e., the IP that the FQDN resolves to)
- `node_type`: `snc0`
- `datacenter`: enter to accept default (or put any value in to identify the datacenter - this field doesn't matter)
- `front_end_https_port`: click enter to accept default of `8443`
- `front_end_management_https_port`: click enter to accept default of `8443`
- `front_end_event_service_port`: click enter to accept default of `8444`
- `web_service_private_key`: cick enter to accept default location
- `web_service_certificate`: click enter to accept default location
- `trusted_ca_bundle`: click enter to accept default location
- `email_address`: type any email (e.g., noreply@domain.com)
- `email_display_name`: noreply
- `service_discovery_encryption_key`: enter to accept default
- `smtp_relay_address`: enter to accept localhost default (can change later if want to use real SMTP)
- Click enter through all remaining options to accept defaults.



3. Edit the configuration file to add optional parameters
```
sudo vi /etc/illumio-pce/runtime_env.yml
```
- `expose_user_invitation_link: true` be added to avoid need for SMTP server during pilot.
- `internal_service_ip:<server_ip>` should be used if multiple NICs are on the box or if using non-RFC 1918 address


4. Check the configuration
```
sudo -u ilo-pce /opt/illumio-pce/illumio-pce-env check
```


5. Start the PCE at Run Level 1
```
sudo -u ilo-pce /opt/illumio-pce/illumio-pce-ctl start --runlevel 1
```


6. Setup Database
```
sudo -u ilo-pce /opt/illumio-pce/illumio-pce-db-management setup
```

7. Set Run Level 5
```
sudo -u ilo-pce /opt/illumio-pce/illumio-pce-ctl set-runlevel 5
```


8. Check Cluster Status

```
sudo -u ilo-pce /opt/illumio-pce/illumio-pce-ctl cluster-status -w
```

9. Create First User
```
sudo -u ilo-pce /opt/illumio-pce/illumio-pce-db-management create-domain --user-name "user@domain.com" --full-name "First Last" --org-name "orgnaization-name"
```
This will prompt you for the password. Remember the password for the first user.

10. Install VEN Library
For permissions, it's recommend to run this from `/tmp/` directory and have the VEN bundle in `/tmp/`
```
sudo -u ilo-pce /opt/illumio-pce/illumio-pce-ctl ven-software-install --orgs all --default --no-prompt /tmp/<ven_bundle
```