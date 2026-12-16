# Receipt-Editor
What's changed
V.0.0.1
Made by claude.ai following this prompt "Act as an expert frontend developer and hardware integration engineer. Create a single-file HTML, CSS, and JavaScript application that generates an editable fuel station receipt (matching the PERTAMINA layout with fields like SPBU Code, Station Name, Address, Phone, Shift, Transaction No, Date/Time, Pulau/Pompa, Product Name, Price/Liter, Volume, Total Price, Operator, Cash Payment, and Footer Note). The app must include a live visual preview box that updates instantly as inputs change, and a JavaScript function using the Web Bluetooth API to connect directly to a RPP02N Bluetooth thermal printer and send text/ESC-POS print commands. Make the layout clean, mobile-friendly, and fully editable by the user"
V.0.0.2
Added uploadable logo
V.0.0.3
Added alignment options (Left, Center, Right) on Logo, Header and footer
V.0.0.4
Enabled controls for bold, normal, and position setting in the Transaction section
V.0.0.5
Added the draggable logo to the preview
V.0.0.6
Changed "Tel" to "Telp."
V.0.0.7
Added the draggable "No Trans" in the preview
V.0.0.8
Fixed the draggable "No Trans" in the preview.
The dashed line can now be turned on or off separately and dragged in the preview
V.0.0.9
Now has a templates section at the of the editor with 5 slots
Slot 1 current receipt named “SPBU”
Slot 2 to 5 tap an empty slot to name and create a new template. It starts from the sample receipt.
Changes are saved automatically into the selected template. Switching templates loads the template’s text, layout, dragged position and logo
Added buttons rename, duplicate, delete (you can’t delete the last template)
It now resets only the selected template, not all of them
Added exports and imports .db, PNG and pdf
V.0.1.0
The hour, minute and second can now be typed manually
V.0.1.1
Location text adjustable to one line
V.0.1.2
Added options with or without “:” and text fill to right alignment


V.0.1.3
Added a manual paragraph
V.0.1.4
Adjusting for a new template or different format
V.0.1.5
Adjusting right and left alignment
V.0.1.6
Adjusting date format
V.0.1.7
Adjusting and being able to reorder some features.
V.0.1.8
Adjusting time format
V.0.1.9
Major updates (fixed some bugs and adjusted some features)
V.0.2.0
Result be able to export to .PDF and .DOCX
V.0.2.1
Adjusted the address section to allow text up to the paper's size
V.0.2.2
Rename all version into beta version project
V.0.2.3
Added new template build from scratch
V.0.2.4
Adjusted spacing around the logo section
Updated application title to “Receipt Editor”
V.0.2.5
Enabled customizable font sizes
V.0.2.6
Fixed font size customization, automatic and manual text scaling adjustments
V.0.2.7
Fixed line customization, automatic and manual text scaling adjustments
V.0.2.8
Every text section in the preview draggable left and right
V.0.2.9
Every size dropdown now has a Custom size option, with width and height from ×1 to ×4
Wider letters mean fewer characters per line: ×2 gives 16, ×3 gives 10, ×4 gives 8
Shift / No. Trans / Date and Transaction details only allow custom height, because their label and value layout needs the full 32 columns
There is a new slider for each of header, shift / no. trans / date, transaction details, payment, and footer
Each runs from -6 to +30 dots and is added on top of the global line height
The setting applies to the preview, the printer, PNG/PDF and DOCX
There is a new checkbox, "Enter (blank lines) follows the font size of its section", which is on by default
The "Enter after this section" lines, the Enter rows inside sections, and the blank lines at the top and bottom now match the size of the line they follow
Tall and Large sections get taller Enters. Small gets about 70%, the same ratio your gaps between sections already use
The blank "Space" blocks in flexible store-receipt mode also follow the line above
V.0.3.0
Added PDF and PNG/JPG import
