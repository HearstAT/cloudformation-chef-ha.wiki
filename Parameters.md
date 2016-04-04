# Cloudformation Parameters to Chef attributes

This is a quick reference section to identify which CF parameters tie directly to chef attributes.

## Cloudformation Creation Parameters

Cloudformation Param            | Cookbook Attribute                                    | Cookbook File
------------------------------- | ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
ChefSubdomain + HostedZone      | default['cf_ha_chef']['api_fqdn']                     | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb)
AnalyticsSubdomain + HostedZone | default['cf_ha_chef']['analytics']['stage_subdomain'] | [opscode-analytics.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/opscode-analytics.erb)
HostedZone                      | default['cf_ha_chef']['domain']                       | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb), [opscode-analytics.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/opscode-analytics.erb)
BackendVIP                      | default['cf_ha_chef']['backend_vip']['ip_address']    | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb)
CitadelBucket                   | default['citadel']['bucket']                          | [sumologic.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/recipes/sumologic.rb), [newrelic.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/recipes/newrelic.rb), [mail.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/recipes/mail.rb)
RestoreFile                     | default['cf_ha_chef']['backup']['restore_file']       | [primary.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/recipes/primary.rb)
BackupEnable                    | default['cf_ha_chef']['backup']['enable_backups']     | [primary.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/recipes/primary.rb)
SignupDisable                   | default['cf_ha_chef']['manage']['signupdisable']      | [manage.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/manage.erb)
SupportEmail                    | default['cf_ha_chef']['manage']['supportemail']       | [manage.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/manage.erb)
MailHost                        | default['cf_ha_chef']['mail']['relayhost']            | [main.cf](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/main.cf.erb)
MailPort                        | default['cf_ha_chef']['mail']['relayport']            | [main.cf](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/main.cf.erb)
LicenseCount                    | default['cf_ha_chef']['licensecount']                 | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb)
EBSMountPath                    | default['cf_ha_chef']['ebs_device']                   | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb), [ebs_volume.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/recipes/ebs_volume.rb)

## Cloudformation Build Parameters

Cloudformation Param | Cookbook Attribute                                      | Cookbook File
-------------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
BackendEBSID         | default['cf_ha_chef']['ebs_volume_id']                  | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb), [ebs_volume.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/recipes/ebs_volume.rb)
BackupBucket         | default['cf_ha_chef']['s3']['backup_bucket']            | [primary.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/recipes/primary.rb)
AccessKey            | default['cf_ha_chef']['aws_access_key_id']              | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb)
SecretKey            | default['cf_ha_chef']['aws_secret_access_key']          | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb)
VIPInternalDNS       | default['cf_ha_chef']['backend_vip']['fqdn']            | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb)
PrimaryIP            | default['cf_ha_chef']['backendprimary']['ip_address']   | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb)
PrimaryInternalDNS   | default['cf_ha_chef']['backendprimary']['fqdn']         | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb)
FailoverIP           | default['cf_ha_chef']['backendfailover']['ip_address']  | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb)
FailoverInternalDNS  | default['cf_ha_chef']['backendfailover']['fqdn']        | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb)
FE01DNS              | default['cf_ha_chef']['frontends']['fe1']['fqdn']       | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb)
FE02DNS              | default['cf_ha_chef']['frontends']['fe2']['fqdn']       | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb)
FE01IP               | default['cf_ha_chef']['frontends']['fe1']['ip_address'] | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb)
FE02IP               | default['cf_ha_chef']['frontends']['fe2']['ip_address'] | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb)
AnalyticsDNS         | default['cf_ha_chef']['analytics']['fqdn']              | [chef-server.rb](https://github.com/HearstAT/cf_ha_chef/blob/master/templates/default/chef_server.erb)
