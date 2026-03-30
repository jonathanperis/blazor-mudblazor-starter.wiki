# Components

## Layout

### MainLayout.razor

The root layout uses MudBlazor's `MudLayout` with:
- `MudAppBar` — Top navigation bar
- `MudDrawer` — Side navigation drawer
- `MudMainContent` — Content area
- `MudThemeProvider` — Material Design theming

### Breadcrumb.razor

Dynamic breadcrumb navigation that updates based on the current route.

## Pages

### Home
Landing page with project information.

### Counter
Interactive counter demonstrating Blazor's reactive data binding.

### Weather
Full CRUD data table using `MudDataGrid` with:
- **AddWeather dialog** — Form to add new weather entries
- **EditWeather dialog** — Inline editing
- **RemoveWeather dialog** — Delete confirmation

## MudBlazor Components Used

- `MudButton`, `MudIconButton`
- `MudDataGrid`, `MudTable`
- `MudDialog`, `MudDialogProvider`
- `MudTextField`, `MudSelect`
- `MudSnackbar`, `MudSnackbarProvider`
- `MudAppBar`, `MudDrawer`, `MudNavMenu`
- `MudThemeProvider`
