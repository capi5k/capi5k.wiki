# Change the number of nodes

see ``` config/deploy/xp5k.rb ```

# Modify roles for a dependency

see ```specs/<dependency>/role.rb````

Examples (choose one of the following):
 
```ruby
def role_*
  # dynamic roles
  $myxp.role_with_name('role').servers # get the assigned server to the xp5k role 'role'
  $myxp.job_with_name('role')['assigned_nodes'] # get the nodes assigned the the job which name is 'role'
  $myxp.get_deployed_nodes('role') # get the nodes deployed in role 'role'.
  # static
  ['node1', 'node2', ...]
end
```ruby