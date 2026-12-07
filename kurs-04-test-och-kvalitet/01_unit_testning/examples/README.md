# Projektmallar: konsolapp + xUnit

Här ligger två zip-filer. Du behöver **bara en av dem**, beroende på vilket verktyg du använder.

| Fil | Till | Packa upp? |
|-----|------|-----------|
| `KonsolXUnit-VisualStudio.zip` | Visual Studio | **Nej.** Kopiera zippen som den är |
| `KonsolXUnit-Rider.zip` | Rider (och terminalen) | **Ja**, packa upp den |

Du behöver också **.NET 11 SDK**. Kolla i en terminal: `dotnet --version` ska börja med `11`.

---

## Visual Studio

Kopiera `KonsolXUnit-VisualStudio.zip` till mallmappen för din version. **Packa inte upp den.**

| Din version | Lägg zippen här |
|-------------|-----------------|
| Visual Studio 2022 | `Dokument\Visual Studio 2022\Templates\ProjectTemplates` |
| Visual Studio 2026 | `Dokument\Visual Studio 18\Templates\ProjectTemplates` |

**Tips för att hitta mappen:** öppna Utforskaren, klistra in `%USERPROFILE%\Documents` i adressfältet och tryck Enter. Ligger din Dokument-mapp i OneDrive? Då är det den mappen som gäller, så leta efter `Visual Studio 2022` eller `Visual Studio 18` där.

Saknas mappen `Templates\ProjectTemplates`? Skapa den. Starta sedan om Visual Studio helt.

Mallen heter **Konsolapp + xUnit-tester** i *Create a new project*.

## Rider

1. Packa upp `KonsolXUnit-Rider.zip`. Du får mappen `konsol-xunit`. Den kan ligga var du vill, till exempel i `Dokument`.
2. Öppna en terminal och installera mallen en gång, med din egen sökväg:

```
dotnet new install C:\Sökväg\till\konsol-xunit
```

3. Skapa projektet i Rider via **New Solution**, eller i terminalen:

```
dotnet new konsol-xunit -n MittProjekt
```

Flytta eller radera inte mappen `konsol-xunit` efteråt utan att först köra `dotnet new uninstall C:\Sökväg\till\konsol-xunit`.

---

Steg för steg, med bilder i text och felsökning, finns i [Genväg: projektmall med konsolapp och xUnit](../notes/projektmall_konsol_xunit.md).

Fastnar du? Skriv i Classroom eller ta det på fredagens handledning. Du klarar det här. 💛

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
