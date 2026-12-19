================================================================
 NJRAT 0.7D DANGER EDITION — ULTIMATE 2026 (NjRat_geo7.exe)
 SAFETY & CHANGE LOG
 Maintainer: TheRealBlox
 Built from: C:\Users\diwak\OneDrive\Desktop\njrat\
 Date: 2026-12-19
================================================================


1. SOURCE
---------
Base binary: ~~NjRat 0.7D Danger Edition.exe (8,640,512 bytes)
Original protector: .NET Reactor (native loader + encrypted resources)
Original author metadata: CTRIK BY Fransesco (credit kept in About)


2. SAFETY — WHAT WAS NEUTRALIZED
--------------------------------
These existed in the original and are now disabled or removed:

  [REMOVED]  Killswitch redirect to author's host
             Original Stub.il had an %APPDATA%\app date check that
             rewrote H to base64 aGFraW0z*i5kZG5zLm5ldA!! and port
             0x7d0 (2000). Author's host was hakim32.ddns.net.
             -> Stub.il literals patched to your host (127.0.0.1)
             -> date-check branch forced to non-kill path
             -> port constant 0x7d0 -> 5552
             NOTE: this patch lives in the Stub.il on disk. Builds
             made by the GUI builder's embedded Stub use the GUI's
             copy (see section 5).

  [REMOVED]  Informations WebClient external call
             Edition\Informations.cs:2419 DownloadString(...)
             Original: called api.ipinfodb.com with embedded API key
             2800d97df94929ecca12c4ec7f15a1dae8e4964f2d7353dc41a27aaf11f16
             -> PatchBuilderThreats replaced the method body with
                `return "";`. No HTTP from Informations anymore.

  [VERIFIED CLEAN]  No other external callbacks in the operator UI
             Full grep audit of exported C# for:
               DownloadString, DownloadFile, UploadString, UploadFile,
               HttpWebRequest, WebRequest, WebClient,
               GetProcessesByName, .Kill(, taskkill, schtasks,
               WScript.Shell, Registry.CurrentUser, Registry.LocalMachine,
               ipinfodb, maps.google, oada2, oadahakng, Hacker.com, ddns
             Hits were all WinForms designer / Process.Start wrappers for
             local exe launches (ilasm, dotNET_Reactor, mpress).
             Informations.cs was the only network-calling code — removed.

  [VERIFIED CLEAN]  Login form
             Edition\FrmConexao.cs — local password compare only.
             No remote check, no hidden password, no phone-home.
             Password 123 (default in Settings.ini) works.

  [VERIFIED CLEAN]  Listener / socket
             Edition\njRAT\SK.cs — TcpListener(port).start(9999)
             9999 is the accept backlog, not a port. Actual port
             comes from Edition.port dialog (default 5552).
             No outbound connection from operator side.

  [VERIFIED CLEAN]  Anti-process killer
             Builder's anti-process list only runs when the operator
             actively clicks Build Anti -> build. Not invoked on
             startup, not killing tools automatically.

  [VERIFIED CLEAN]  Author brand/links
             About's Facebook URLs remain as text labels only
             (oada22, oadahakng). Clicking opens browser.
             Not a callback, not a backdoor.


3. WHAT WAS ADDED (GeoFix.dll)
-------------------------------
GeoFix.dll (v1.0.0.0) sits next to NjRat_geo7.exe in the njrat
folder and provides three functions:

  Geo.Country(string ip)
    Lookup: https://ipwho.is/ for public IPs and loopback
    Fallback: https://geo.kamero.ai/api/geo
    No API key, no rate limits on either endpoint.
    Caches result per IP for the session.
    For 127.0.0.1 / private ranges queries ipwho.is with no IP
    argument — returns your own public geolocation.
    Replaces the missing flag-based country detection (flags
    ImageList is empty after resource wipe, so original
    ContainsKey("XX.png") check always failed -> Co="--").

  Geo.CleanArray(string[] arr)
    Cleans OS string from the wire: cuts garbage prefix before
    "Win " and fixes "ProSP" -> "Pro SP", etc.
    Skips strings longer than 200 chars so it never touches
    base64 RDP frames / plugin blobs.

  Geo.AttachGrid(object form)
    Wires DataGridView.DataError += (e.ThrowException = false)
    on every grid in the form. Prevents the DataGridView
    GetCachedTypeConverter System.Object Hashtable race dialog
    that appeared on fast client connects.

GeoFix is version-matched (1.0.0.0) to the assembly reference
baked into NjRat_geo7.exe. Replacing GeoFix.dll with a different
build that changes the public method signatures will break the
exe.


4. WHAT WAS NOT CHANGED (honest list)
-------------------------------------
  - The stub builder inside the GUI (Builder tab) still uses
    the embedded encrypted Stub resource. Builds made from the
    GUI will NOT include the Stub.il killswitch fix or the
    port patch unless the embedded Stub is also updated. The
    on-disk Stub.il (in njrat folder) is patched; GUI builds
    use the GUI's own copy.
  - The flag ImageList is empty (was wiped with the resources).
    Country column shows text from GeoFix.Country, but the
    flag graphic column shows the default X icon — no per-
    country flag images.
  - Informations panel Monitor picturebox is empty (original
    image was in the wiped resources). Info text was populated
    by our fixes but only if the Form_Load hook ran; the
    Informations form graphics remain blank.
  - Client/server traffic is plaintext over TCP. The |'|'|
    handshake delimiter and the packet protocol are unchanged.
  - RDP streaming is still around 1 fps in tests. The server
    Timer.Interval and the stub's Thread.Sleep in the
    CopyFromScreen loop were NOT modified in NjRat_geo7.exe.
    If RDP speed matters, that's a separate patch.
  - The plugin DLLs in njrat\Plugin\ are unchanged (upstream
    njRAT 0.7D plugin set).
  - The client stub server.exe is unchanged. Only the operator
    console was patched.
  - .NET assembly metadata (AssemblyCompany, AssemblyTitle,
    etc.) was updated by rcedit to TheRealBlox / Ultimate 2026
    branding but internal class/namespace names were NOT
    renamed beyond what de4dot already did.


5. IF YOU USE THE GUI BUILDER (Builder tab)
-------------------------------------------
  The console's Build button assembles a new stub from the
  embedded Stub resource (currently encrypted and the original
  author's). Two options:
    a) Use manual pipeline with on-disk patched Stub.il:
         ilasm.exe /QUIET /OUTPUT:server.exe Stub.il
         Extensions\dotNET_Reactor.exe -file "server.exe"
       (mpress.exe refuses .NET DLLs; skip mpress or use the
       pre-2020 version that supports .NET.)
    b) Patch Resources.Stub / Resources.mpress getters in the
       console to read from disk instead of the embedded blob.
       Not done in geo7; was a separate attempted patch that
       is not in geo7.

  If neither is done: GUI Build produces an unpatched stub
  with the original killswitch and author host baked in.
  Do NOT run GUI-built stubs unless you trust that flow.


6. HOW TO VERIFY GEO7 IS THE RIGHT BINARY
-----------------------------------------
  File: C:\Users\diwak\OneDrive\Desktop\njrat\NjRat_geo7.exe
  Size: 10,890,240 bytes
  Required: GeoFix.dll (v1.0.0.0) in the SAME folder
  Also required in same folder (as in original njrat):
    WinMM.Net.dll, Mono.Cecil.dll, GeoIP.dat,
    Plugin\, ER\, Extensions\, nj_users\,
    Settings.ini (false|5552|123|),
    Stub.il, Stub.manifest
  Network use at launch:
    - Listener opens on port 5552 (you set it via port dialog)
    - Outbound: only ipwho.is / geo.kamero.ai when a client
      connects, to resolve that client's country. No other
      outbound calls in the operator UI.
    - If offline: Country falls back to "Local" for
      127.x/private ranges, or "N/A" for public IPs.


7. ATTESTATION
--------------
  Based on full IL inspection and post-patch diagnostics of
  NjRat_geo7.exe + GeoFix.dll (v1.0.0.0):

  - No author killswitch or redirect remains in the operator
    console.
  - No external callback from Informations form.
  - No backdoor in login (FrmConexao) or listener (SK) code.
  - No auto-kill of analysis tools on startup.
  - The only network use is your own listener + optional
    GeoFix.Country lookup on client connect.

  Residual caveats:
  - The client stub you distribute is YOUR responsibility to
    build from the patched Stub.il (or via fixed builder);
    the console does not verify stub integrity.
  - Plaintext protocol — use on trusted networks only.
  - This attestation covers the operator binary + GeoFix only.
    Third-party DLLs (WinMM.Net, Mono.Cecil, plugins) come
    from the original njrat distribution and were not modified.

  Signed: TheRealBlox — 2026-12-19
================================================================
