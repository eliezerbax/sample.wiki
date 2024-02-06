builder.Services.AddCors(options =>
{
    var origins = new List<string>();

    if (builder.Environment.IsEnvironment(DealerEnvironments.LOCAL))
    {
        origins.Add("http://localhost:4200");
        origins.Add("https://localhost:4200");
    }
    else
    {
        var uiUrl = builder.Configuration.GetValue<string>("UISettings:BaseUrl") ?? string.Empty;
        var wwwUiUrl = uiUrl.AddWwwToUrl();

        origins.Add(uiUrl);

        if (!uiUrl.Equals(wwwUiUrl)) origins.Add(wwwUiUrl);
    }

    options.AddPolicy("DealersCorsPolicy", policy =>
        policy.WithOrigins(origins.ToArray())
            .AllowAnyMethod()
            .AllowAnyHeader()
            .AllowCredentials()
            .WithExposedHeaders("Content-Disposition")
    );
});
