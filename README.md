SUSPENSION WIZARD 2.05
Durrys Customs · Windows installer · build 2.0.5.3

FREE RELEASE AND USE AT YOUR OWN RISK

Durrys Customs provides this software and its Fusion add-in free of charge
under the MIT licence. To the maximum extent permitted by law, the software
is provided as is and without warranty. Durrys Customs and the contributors
exclude liability to that extent for claims, losses, damage or injury from
using the software or relying on its output. You are responsible for your
design decisions and for independently verifying results before vehicle work.
These limits preserve all rights, remedies and liabilities that cannot
lawfully be excluded. See Terms and Conditions.txt and LICENSE.

INSTALL

1. Double-click SuspensionWizard-2.05-Setup.exe. You can run it on its own.
2. Click Next, read the terms and choose I accept the terms and conditions
   to continue.
3. Keep the recommended install folder, click Browse for an existing folder,
   or click New folder to choose a parent and name a folder. Setup creates
   the new folder at installation. Choose a location your account can write to.
4. Keep the Autodesk Fusion add-in selected if you use Fusion. The desktop
   shortcut is optional. Setup always adds Suspension Wizard to Start.
5. Click Install. Leave Launch Suspension Wizard selected to open it at the end.

Windows 11 is recommended. The setup also supports Windows 10 22H2 with
.NET Framework 4.8 or later. Autodesk Fusion has its own system requirements.
Setup records an install log in the Windows temporary folder. The installer
is unsigned and Windows can display an unknown publisher notice.

PIN TO THE TASKBAR

Open Suspension Wizard from Start or the desktop. Right-click its Durrys
Customs logo on the taskbar and select Pin to taskbar. Windows stores this
choice for your account.

USE THE FUSION ADD-IN

If you included the add-in, restart Autodesk Fusion. In the Design workspace,
select Utilities > Add-ins > Scripts and Add-Ins. Find SuspensionWizardFusion
under Add-Ins and enable Run if necessary. Leave Run on Startup selected.

Open Utilities > Add-ins > Suspension Wizard Pivots. Choose the axle and
layout, set tyre and wheelbase values, then select the named references.
Click Send pivots. Fusion can open the installed Wizard automatically, even
if you chose a different install folder. If a design is open, the selected
axle updates. Keep selecting and sending corrections from the Fusion panel.

Manual Fusion Add-in.zip is for installing the add-in yourself. Its README
shows where to put the files. Run the Windows Setup first so the add-in can
find Wizard. Use the add-in and Wizard from the same Windows account.

UPDATE OR REMOVE

Close Suspension Wizard before updating. Run Setup again to update. To remove
the program, select Uninstall on Setup's Welcome page or
open Windows Settings > Apps > Installed apps > Suspension Wizard > Uninstall.
To move an existing installation, uninstall it, then choose the new folder
in Setup. Restart Fusion after an add-in update or removal.

If you manually added a separate copy in Fusion, stop and remove it through
Scripts and Add-Ins. Saved projects are stored where you saved them and can
be opened again after reinstalling.

UNATTENDED INSTALLATION

For /SILENT or /VERYSILENT installations, use /ACCEPTTERMS=1 after reviewing
Terms and Conditions.txt.
