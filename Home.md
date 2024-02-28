Access to XMLHttpRequest at 'https://localhost:7169/api/Listar' from origin 'http://localhost:53791' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.

builder.Services.AddCors(options =>
{
    options.AddPolicy(name: "AllowSpecificOrigin",
                      builder =>
                      {
                          builder.WithOrigins("*")
                                 .AllowAnyMethod()
                                 .AllowAnyHeader();
                      });
});
