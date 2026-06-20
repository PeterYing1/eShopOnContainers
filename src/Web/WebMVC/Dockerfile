FROM mcr.microsoft.com/dotnet/core/aspnet:3.1 AS base
WORKDIR /app
EXPOSE 80

FROM mcr.microsoft.com/dotnet/core/sdk:3.1 AS build
WORKDIR /src

# It's important to keep lines from here down to "COPY . ." identical in all Dockerfiles
# to take advantage of Docker's build cache, to speed up local container builds
COPY "eShopOnContainers-ServicesAndWebApps.sln" "eShopOnContainers-ServicesAndWebApps.sln"

COPY "ApiGateways/Mobile.Bff.Shopping/aggregator/Mobile.Shopping.HttpAggregator.csproj" "ApiGateways/Mobile.Bff.Shopping/aggregator/Mobile.Shopping.HttpAggregator.csproj"
COPY "ApiGateways/Web.Bff.Shopping/aggregator/Web.Shopping.HttpAggregator.csproj" "ApiGateways/Web.Bff.Shopping/aggregator/Web.Shopping.HttpAggregator.csproj"
COPY "BuildingBlocks/Devspaces.Support/Devspaces.Support.csproj" "BuildingBlocks/Devspaces.Support/Devspaces.Support.csproj"
COPY "BuildingBlocks/EventBus/EventBus/EventBus.csproj" "BuildingBlocks/EventBus/EventBus/EventBus.csproj"
COPY "BuildingBlocks/EventBus/EventBusRabbitMQ/EventBusRabbitMQ.csproj" "BuildingBlocks/EventBus/EventBusRabbitMQ/EventBusRabbitMQ.csproj"
COPY "BuildingBlocks/EventBus/EventBusServiceBus/EventBusServiceBus.csproj" "BuildingBlocks/EventBus/EventBusServiceBus/EventBusServiceBus.csproj"
COPY "BuildingBlocks/EventBus/IntegrationEventLogEF/IntegrationEventLogEF.csproj" "BuildingBlocks/EventBus/IntegrationEventLogEF/IntegrationEventLogEF.csproj"
COPY "BuildingBlocks/WebHostCustomization/WebHost.Customization/WebHost.Customization.csproj" "BuildingBlocks/WebHostCustomization/WebHost.Customization/WebHost.Customization.csproj"
COPY "Services/Basket/Basket.API/Basket.API.csproj" "Services/Basket/Basket.API/Basket.API.csproj"
COPY "Services/Basket/Basket.FunctionalTests/Basket.FunctionalTests.csproj" "Services/Basket/Basket.FunctionalTests/Basket.FunctionalTests.csproj"
COPY "Services/Basket/Basket.UnitTests/Basket.UnitTests.csproj" "Services/Basket/Basket.UnitTests/Basket.UnitTests.csproj"
COPY "Services/Catalog/Catalog.API/Catalog.API.csproj" "Services/Catalog/Catalog.API/Catalog.API.csproj"
COPY "Services/Catalog/Catalog.FunctionalTests/Catalog.FunctionalTests.csproj" "Services/Catalog/Catalog.FunctionalTests/Catalog.FunctionalTests.csproj"
COPY "Services/Catalog/Catalog.UnitTests/Catalog.UnitTests.csproj" "Services/Catalog/Catalog.UnitTests/Catalog.UnitTests.csproj"
COPY "Services/Identity/Identity.API/Identity.API.csproj" "Services/Identity/Identity.API/Identity.API.csproj"
COPY "Services/Location/Locations.API/Locations.API.csproj" "Services/Location/Locations.API/Locations.API.csproj"
COPY "Services/Location/Locations.FunctionalTests/Locations.FunctionalTests.csproj" "Services/Location/Locations.FunctionalTests/Locations.FunctionalTests.csproj"
COPY "Services/Marketing/Marketing.API/Marketing.API.csproj" "Services/Marketing/Marketing.API/Marketing.API.csproj"
COPY "Services/Marketing/Marketing.FunctionalTests/Marketing.FunctionalTests.csproj" "Services/Marketing/Marketing.FunctionalTests/Marketing.FunctionalTests.csproj"
COPY "Services/Ordering/Ordering.API/Ordering.API.csproj" "Services/Ordering/Ordering.API/Ordering.API.csproj"
COPY "Services/Ordering/Ordering.BackgroundTasks/Ordering.BackgroundTasks.csproj" "Services/Ordering/Ordering.BackgroundTasks/Ordering.BackgroundTasks.csproj"
COPY "Services/Ordering/Ordering.Domain/Ordering.Domain.csproj" "Services/Ordering/Ordering.Domain/Ordering.Domain.csproj"
COPY "Services/Ordering/Ordering.FunctionalTests/Ordering.FunctionalTests.csproj" "Services/Ordering/Ordering.FunctionalTests/Ordering.FunctionalTests.csproj"
COPY "Services/Ordering/Ordering.Infrastructure/Ordering.Infrastructure.csproj" "Services/Ordering/Ordering.Infrastructure/Ordering.Infrastructure.csproj"
COPY "Services/Ordering/Ordering.SignalrHub/Ordering.SignalrHub.csproj" "Services/Ordering/Ordering.SignalrHub/Ordering.SignalrHub.csproj"
COPY "Services/Ordering/Ordering.UnitTests/Ordering.UnitTests.csproj" "Services/Ordering/Ordering.UnitTests/Ordering.UnitTests.csproj"
COPY "Services/Payment/Payment.API/Payment.API.csproj" "Services/Payment/Payment.API/Payment.API.csproj"
COPY "Services/Webhooks/Webhooks.API/Webhooks.API.csproj" "Services/Webhooks/Webhooks.API/Webhooks.API.csproj"
COPY "Tests/Services/Application.FunctionalTests/Application.FunctionalTests.csproj" "Tests/Services/Application.FunctionalTests/Application.FunctionalTests.csproj"
COPY "Web/WebhookClient/WebhookClient.csproj" "Web/WebhookClient/WebhookClient.csproj"
COPY "Web/WebMVC/WebMVC.csproj" "Web/WebMVC/WebMVC.csproj"
COPY "Web/WebSPA/WebSPA.csproj" "Web/WebSPA/WebSPA.csproj"
COPY "Web/WebStatus/WebStatus.csproj" "Web/WebStatus/WebStatus.csproj"

COPY "docker-compose.dcproj" "docker-compose.dcproj"

COPY "NuGet.config" "NuGet.config"

RUN dotnet restore "eShopOnContainers-ServicesAndWebApps.sln"

COPY . .
WORKDIR /src/Web/WebMVC
RUN mkdir -p wwwroot/lib/jquery wwwroot/lib/bootstrap wwwroot/lib/jquery-validation-unobtrusive wwwroot/lib/jquery-validate wwwroot/lib/toastr "wwwroot/lib/@microsoft/signalr" \
 && curl -sL https://cdnjs.cloudflare.com/ajax/libs/jquery/3.4.1/jquery.js -o wwwroot/lib/jquery/jquery.js \
 && curl -sL https://cdnjs.cloudflare.com/ajax/libs/jquery/3.4.1/jquery.min.js -o wwwroot/lib/jquery/jquery.min.js \
 && curl -sL https://unpkg.com/bootstrap@4.3.1/dist/css/bootstrap.css -o wwwroot/lib/bootstrap/bootstrap.css \
 && curl -sL https://unpkg.com/bootstrap@4.3.1/dist/css/bootstrap.css.map -o wwwroot/lib/bootstrap/bootstrap.css.map \
 && curl -sL https://unpkg.com/bootstrap@4.3.1/dist/css/bootstrap.min.css -o wwwroot/lib/bootstrap/bootstrap.min.css \
 && curl -sL https://unpkg.com/bootstrap@4.3.1/dist/css/bootstrap.min.css.map -o wwwroot/lib/bootstrap/bootstrap.min.css.map \
 && curl -sL https://unpkg.com/bootstrap@4.3.1/dist/js/bootstrap.js -o wwwroot/lib/bootstrap/bootstrap.js \
 && curl -sL https://unpkg.com/bootstrap@4.3.1/dist/js/bootstrap.min.js -o wwwroot/lib/bootstrap/bootstrap.min.js \
 && curl -sL https://cdnjs.cloudflare.com/ajax/libs/jquery-validation-unobtrusive/3.2.11/jquery.validate.unobtrusive.js -o wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js \
 && curl -sL https://cdnjs.cloudflare.com/ajax/libs/jquery-validation-unobtrusive/3.2.11/jquery.validate.unobtrusive.min.js -o wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js \
 && curl -sL https://cdnjs.cloudflare.com/ajax/libs/jquery-validate/1.19.0/jquery.validate.js -o wwwroot/lib/jquery-validate/jquery.validate.js \
 && curl -sL https://cdnjs.cloudflare.com/ajax/libs/jquery-validate/1.19.0/jquery.validate.min.js -o wwwroot/lib/jquery-validate/jquery.validate.min.js \
 && curl -sL https://cdnjs.cloudflare.com/ajax/libs/toastr.js/2.1.4/toastr.js -o wwwroot/lib/toastr/toastr.js \
 && curl -sL https://cdnjs.cloudflare.com/ajax/libs/toastr.js/2.1.4/toastr.min.js -o wwwroot/lib/toastr/toastr.min.js \
 && curl -sL https://cdnjs.cloudflare.com/ajax/libs/toastr.js/2.1.4/toastr.css -o wwwroot/lib/toastr/toastr.css \
 && curl -sL https://cdnjs.cloudflare.com/ajax/libs/toastr.js/2.1.4/toastr.min.css -o wwwroot/lib/toastr/toastr.min.css \
 && curl -sL "https://unpkg.com/@microsoft/signalr@latest/dist/browser/signalr.js" -o "wwwroot/lib/@microsoft/signalr/signalr.js" \
 && curl -sL "https://unpkg.com/@microsoft/signalr@latest/dist/browser/signalr.min.js" -o "wwwroot/lib/@microsoft/signalr/signalr.min.js"
RUN dotnet publish --no-restore -c Release -o /app /p:RestoreLibraries=false

FROM build AS publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app .
ENTRYPOINT ["dotnet", "WebMVC.dll"]
