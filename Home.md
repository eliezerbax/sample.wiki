public void ConfigureServices(IServiceCollection services)
{
    services.AddCors(options =>
    {
        options.AddPolicy(name: "AllowSpecificOrigin",
                          builder =>
                          {
                              builder.WithOrigins("http://localhost:4200")
                                     .AllowAnyMethod()
                                     .AllowAnyHeader();
                          });
    });

    // Restante da configuração...
}

public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    // Outras configurações...

    app.UseRouting();

    // Aplicar a política de CORS
    app.UseCors("AllowSpecificOrigin");

    app.UseAuthorization();

    app.UseEndpoints(endpoints =>
    {
        endpoints.MapControllers();
    });
}
