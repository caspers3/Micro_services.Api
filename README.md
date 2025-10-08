
# FileUpload.API — UploadDb Fix Pack

Bu paket, **FileUploadDb** veritabanının EF Core ile otomatik oluşturulmasını sağlar.

## İçerik
- `FileUpload.API/Models/UploadFile.cs` → temel tablo (upload.UploadFiles)
- `FileUpload.API/Data/UploadDbContext.cs` → DbContext (default schema: `upload`)
- `FileUpload.API/Program.Sample.cs` → Program.cs örneği (kendi dosyanla karşılaştırıp gerekli satırları ekle)
- `FileUpload.API.appsettings.json` → SQLEXPRESS bağlantısı (`UploadDb`)
- `scripts/Upload_AddMigration_Update.ps1` → NET8 paketlerini kurar, `InitialUpload` migration'ını ekler ve DB'yi günceller

## Adımlar
1. Dosyaları projene kopyala (klasör yapısını koru).
2. `FileUpload.API/appsettings.json` dosyana örnekteki `ConnectionStrings` bölümünü ekle/uygula.
3. `Program.cs` içinde aşağıları **olduğundan emin ol**:
   - `builder.Services.AddDbContext<UploadDbContext>(...)`
   - Uygulama başlarken:
     ```csharp
     using (var scope = app.Services.CreateScope())
     {
         var db = scope.ServiceProvider.GetRequiredService<UploadDbContext>();
         await db.Database.MigrateAsync();
     }
     ```
4. PowerShell'de çözüm kökünde:
   ```powershell
   ./scripts/Upload_AddMigration_Update.ps1
   ```
   (Ya da tek tek `dotnet add package ...`, `dotnet ef migrations add ...`, `dotnet ef database update` komutlarını çalıştır.)

5. Uygulamayı çalıştır: `dotnet run --project FileUpload.API --urls http://localhost:5104`
   - SQL Server'da **UploadDb** altında `upload.UploadFiles` tablosu oluşmuş olmalı.

İyi çalışmalar! 🚀
