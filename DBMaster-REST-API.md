dbmaster-gwt: com.branegy.dbmaster.rest.api

    @Path("/projects/{projectName}/applications")
    ApplicationRestResource getApplication(@PathParam("projectName") String projectName);
          @GET
          Response getApplications(@QueryParam("exclude") String exclude);
RETURN applications          
          
    
    @Path("/projects/{projectName}/databases")
    DatabaseRestResource getDatabase(@PathParam("projectName") String projectName);
          @GET
          Response getDatabases(@QueryParam("exclude") String exclude);
RETURN databases
    
    @Path("/projects/{projectName}/connections")
    ConnectionRestResource getConnections(@PathParam("projectName") String projectName);
          @GET
          Response getConnections(@QueryParam("exclude") String exclude);
RETURN connections
          
    @Path("/projects/{projectName}/servers")
    ServerRestResource getServer(@PathParam("projectName") String projectName);
          @GET
          Response getServers(@QueryParam("exclude") String exclude);
RETURN servers          
    
    @Path("/projects/{projectName}/jobs")
    JobRestResource getJob(@PathParam("projectName") String projectName);
          @GET
          Response getJobs(@QueryParam("exclude") String exclude);
RETURN jobs          
          @POST
          Response createJob(@QueryParam("exclude") String exclude,JsonCreateMap body);
RETURN job            
          @Path("/{id}")
          @GET
          Response getJob(@PathParam("id") long id, @QueryParam("exclude") String exclude);
RETURN job           
          @Path("/{id}")
          @DELETE
          Response deleteJob(@PathParam("id") long id, @QueryParam("exclude") String exclude);
RETURN job            
          @Path("/{id}")
          @PUT
          @Consumes(MediaType.APPLICATION_JSON)
          Response saveJob(@PathParam("id") long id, @QueryParam("exclude") String exclude, JsonUpdateMap body);
RETURN job 
    
    @Path("/projects/{projectName}/fields")
    CustomFieldRestResource getCustomFields(@PathParam("projectName") String projectName);
          @GET
          Response getCustomFields(@QueryParam("exclude") String exclude);
RETURN customFields

Sample call using curl

curl "http://127.0.0.1:7771/api/projects/PROJECT_NAME/connections" -H "x-api-key:API_KEY"

http://127.0.0.1:7771/api/projects/PROJECT_NAME/connections?exclude=ServerInfo