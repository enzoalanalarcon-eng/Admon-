 #
 body shaped 
 mum _& BSF and Jordan are you in tomorrow morning 
 public void ConfigureServices(IServiceCollection services)
{
  services.AddBugsnag(configuration => {
    configuration.ApiKey = "3a210023c8017acd52ac11c85c972383";
  });
}
services.Configure<BugsnagConfiguration>(Configuration.GetSection("Bugsnag"));
services.AddBugsnag();{
  "Bugsnag": {
    "ApiKey": "3a210023c8017acd52ac11c85c972383"
  }
}dotnet user-secrets set "Bugsnag:ApiKey" "3a210023c8017acd52ac11c85c972383"services.Configure<BugsnagConfiguration>(Configuration.GetSection("Bugsnag"));
services.AddBugsnag();services.AddBugsnag(configuration =>
{
    configuration.ApiKey = Configuration["Bugsnag:ApiKey"];
    configuration.AppVersion = typeof(Startup).Assembly.GetName().Version?.ToString();
    configuration.ReleaseStage = Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT");
    configuration.AutoNotify = true;
    configuration.AutoCaptureSessions = true;
});{
  "Bugsnag": {
    "ApiKey": "3a210023c8017acd52ac11c85c972383"
  }
}services.AddBugsnag(configuration =>
{
    configuration.ApiKey = Configuration["Bugsnag:ApiKey"];
    configuration.AppVersion = typeof(Startup).Assembly.GetName().Version?.ToString();
    configuration.ReleaseStage = Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT");
    configuration.AutoNotify = true;
    configuration.AutoCaptureSessions = true;
});configuration.AppVersionconfiguration.ReleaseStageconfiguration.AutoNotifyconfiguration.AutoCaptureSessionsconfiguration.AutoCaptureSessionsconfiguration.AutoCaptureSessionsconfiguration.AutoNotifyconfiguration.ReleaseStagepublic void ConfigureServices(IServiceCollection services)
{
  services.AddBugsnag(configuration => {
    configuration.ApiKey = "3a210023c8017acd52ac11c85c972383";
  });
}public void ConfigureServices(IServiceCollection services)
{
  services.AddBugsnag(configuration => {
    configuration.ApiKey = "3a210023c8017acd52ac11c85c972383";
  });
}services.AddBugsnag(configuration =>
{
    configuration.ApiKey = Configuration["Bugsnag:ApiKey"];
    configuration.AppVersion = typeof(Startup).Assembly.GetName().Version?.ToString();
    configuration.ReleaseStage = Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT");
    configuration.AutoNotify = true;
    configuration.AutoCaptureSessions = true;
});configuration.AppVersiondotnet user-secrets set "Bugsnag:ApiKey" "3a210023c8017acd52ac11c85c972383"services.Configure<BugsnagConfiguration>(Configuration.GetSection("Bugsnag"));
services.AddBugsnag();services.Configure<BugsnagConfiguration>(Configuration.GetSection("Bugsnag"));
services.AddBugsnag();{
  "Bugsnag": {
    "ApiKey": "3a210023c8017acd52ac11c85c972383"
  }
}configuration.ApiKeyconfiguration.ApiKey{
  "Bugsnag": {
    "ApiKey": "3a210023c8017acd52ac11c85c972383"
  }
}services.AddBugsnag(configuration =>
{
    configuration.ApiKey = Configuration["Bugsnag:ApiKey"];
    configuration.AppVersion = typeof(Startup).Assembly.GetName().Version?.ToString();
    configuration.ReleaseStage = Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT");
    configuration.AutoNotify = true;
    configuration.AutoCaptureSessions = true;
});configuration.AutoNotifyconfiguration.ReleaseStageconfiguration.AppVersion
