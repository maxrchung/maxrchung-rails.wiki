When I try to update a project, I get an error where the site tries to redirect me to a URL like: http://containers-cloud-options.containers.internal:3000/projects/56

I think this is most likely happening because Rails is trying to redirect me using the hostname in the private DNS namespace. But my computer can't reach that publicly. Not sure if this is a problem with NGINX or if it's something in Rails.

Some research:
- https://github.com/maxrchung/maxrchung-cloud-cdk/blob/001cd1317980a5878b1819a94503ef0d8fb01eb6/lib/maxrchung-cloud-cdk-stack.ts#L202-L208
- https://github.com/maxrchung/database-scripts/blob/f687aa78ed5f5f2545d80135a7251f918977f6ff/nginx.conf#L37-L46
- https://github.com/maxrchung/maxrchung-rails/blob/5baa8704aa7424a2fbab1f9949ee9f2fb61b646b/app/controllers/projects_controller.rb#L35
- https://stackoverflow.com/questions/2660172/how-do-i-set-default-host-for-url-helpers-in-rails