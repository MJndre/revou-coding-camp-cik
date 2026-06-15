# Requirements Document

## Introduction

Website pemesanan makanan dan minuman untuk matcha cafe bertema modern dengan visual glassmorphism. Platform ini memungkinkan pelanggan melihat menu, memesan makanan/minuman, mengelola keranjang belanja, dan menyelesaikan transaksi secara online. Dibangun dengan HTML5, Tailwind CSS, dan Vanilla JavaScript tanpa backend — menggunakan localStorage untuk persistensi data sesi.

## Glossary

- **Ordering_System**: Keseluruhan sistem web pemesanan matcha cafe
- **Menu_Page**: Halaman utama yang menampilkan seluruh daftar menu
- **Cart**: Keranjang belanja yang menyimpan item pesanan pengguna
- **Cart_Manager**: Komponen yang mengelola operasi keranjang (tambah, hapus, update)
- **Order_Summary**: Halaman ringkasan pesanan sebelum konfirmasi
- **Checkout_Form**: Formulir pengisian data pelanggan dan detail pesanan
- **Filter_Component**: Komponen untuk menyaring menu berdasarkan kategori
- **Search_Component**: Komponen untuk mencari item menu berdasarkan nama
- **Menu_Item**: Satu entri produk dalam menu (nama, deskripsi, harga, kategori, gambar)
- **Category**: Klasifikasi menu (contoh: Matcha Drinks, Snacks, Desserts, Specials)
- **Toast_Notification**: Notifikasi pop-up sementara untuk konfirmasi aksi pengguna
- **LocalStorage**: Penyimpanan browser untuk persistensi data keranjang dalam sesi
- **Glassmorphism**: Efek visual modern dengan latar transparan, blur, dan border halus
- **Quantity**: Jumlah unit item yang dipesan dalam satu baris keranjang

---

## Requirements

### Requirement 1: Tampilan Halaman Menu Utama

**User Story:** As a customer, I want to see a visually appealing menu page with matcha-themed design, so that I can browse available food and drinks easily.

#### Acceptance Criteria

1. WHEN the Menu_Page first loads, THE Ordering_System SHALL display a hero section that occupies 100% of the viewport height with a matcha-themed gradient background, the cafe name, and a tagline.
2. THE Menu_Page SHALL display all Menu_Item entries in a responsive grid layout: 1 column on viewports narrower than 768px, 2 columns on viewports between 768px and 1023px, and 3 columns on viewports 1024px and wider.
3. WHEN the Menu_Page loads, THE Ordering_System SHALL render each Menu_Item card with its name, description, price formatted as "Rp X.XXX" (e.g., Rp 45.000), category badge, and product image.
4. IF a Menu_Item has no product image, THEN THE Ordering_System SHALL display a matcha-themed placeholder image in place of the missing image.
5. THE Menu_Page SHALL apply glassmorphism styling (semi-transparent background, backdrop-filter blur, 1px solid border with 20% opacity) to all Menu_Item cards.
6. WHILE any page of the Ordering_System is displayed, THE Ordering_System SHALL show a sticky navigation bar at the top containing the cafe logo, cart icon with item count badge (showing 0 when cart is empty), and page title.

---

### Requirement 2: Filter dan Pencarian Menu

**User Story:** As a customer, I want to filter and search the menu, so that I can quickly find the items I want.

#### Acceptance Criteria

1. THE Filter_Component SHALL display category filter buttons for all available categories (Semua, Matcha Drinks, Snacks, Desserts, Specials), with the active filter button visually distinguished (e.g., filled/highlighted style) from inactive buttons.
2. WHEN the Menu_Page loads, THE Ordering_System SHALL set the active filter to "Semua" and display all Menu_Item entries.
3. WHEN a customer clicks a category filter button, THE Filter_Component SHALL display only Menu_Item entries belonging to that category within 100ms and update the active filter visual indicator.
4. WHEN a customer types in the Search_Component input field, THE Ordering_System SHALL filter and display only Menu_Item entries whose names contain the search query (case-insensitive) within 200ms of each keystroke.
5. WHEN both a category filter and search query are active simultaneously, THE Ordering_System SHALL display only Menu_Item entries that satisfy both conditions.
6. IF no Menu_Item matches the current filter or search criteria, THEN THE Menu_Page SHALL display an empty state message indicating no items were found.
7. WHEN a customer deletes all text from the Search_Component input field (resulting in an empty string), THE Ordering_System SHALL restore the full menu list filtered only by the currently active category.

---

### Requirement 3: Manajemen Keranjang Belanja

**User Story:** As a customer, I want to add items to my cart and manage quantities, so that I can build my order before checkout.

#### Acceptance Criteria

1. WHEN a customer clicks the "Tambah ke Keranjang" button on a Menu_Item card, THE Cart_Manager SHALL add that item to the Cart with a Quantity of 1 if the item is not already in the Cart.
2. WHEN a customer clicks "Tambah ke Keranjang" on a Menu_Item already in the Cart whose current Quantity is less than 99, THE Cart_Manager SHALL increment the Quantity of that item by 1; IF the current Quantity is already 99, THEN the Quantity SHALL remain at 99 and no further increment SHALL occur.
3. WHEN a customer changes the Quantity of a Cart item to a value between 1 and 99, THE Cart_Manager SHALL update the item's Quantity and recalculate the subtotal for that item.
4. WHEN a customer sets a Cart item's Quantity to 0 or clicks the remove button, THE Cart_Manager SHALL remove that item from the Cart.
5. WHEN a Cart item is added, updated, or removed, THE Cart_Manager SHALL persist the updated Cart contents to LocalStorage immediately after the operation completes.
6. WHEN the Ordering_System loads, THE Cart_Manager SHALL attempt to restore Cart contents from LocalStorage; IF the stored data is missing or cannot be parsed, THE Cart_Manager SHALL initialize an empty Cart.
7. THE Cart_Manager SHALL display the current total price of all Cart items in IDR format, calculated as the sum of (price × quantity) for all items.
8. WHEN the Cart is empty, THE Ordering_System SHALL display an empty cart state with visible text (e.g., "Keranjang kosong") and a clickable link or button that navigates to the Menu_Page.
9. WHEN LocalStorage is unavailable or a write operation fails, THE Cart_Manager SHALL maintain the Cart in-memory for the current session and display a non-blocking notice to the customer that the cart will not be saved.

---

### Requirement 4: Panel Keranjang Slide-in

**User Story:** As a customer, I want to view and manage my cart in a slide-in panel, so that I can review my order without leaving the menu page.

#### Acceptance Criteria

1. WHEN a customer clicks the cart icon in the navigation bar, THE Ordering_System SHALL display a slide-in cart panel from the right side of the screen with a smooth animation completing in 300ms.
2. WHEN the cart panel is open and a customer clicks outside the panel or the close button, THE Ordering_System SHALL hide the cart panel with a smooth slide-out animation completing in 300ms.
3. THE Cart panel SHALL display all Cart items with their name, Quantity controls (increment/decrement buttons), subtotal per item formatted in IDR, and a remove button.
4. THE Cart panel SHALL display the total item count and total price at the bottom; WHEN the Cart contains at least 1 item, THE Cart panel SHALL show a "Lanjut ke Checkout" button; WHEN the Cart is empty, THE "Lanjut ke Checkout" button SHALL be hidden or disabled.
5. WHEN the Cart contains at least 1 item, THE Ordering_System SHALL display a numeric badge on the cart icon reflecting the total Quantity of all items in the Cart; WHEN the Cart is empty, THE cart icon badge SHALL be hidden.

---

### Requirement 5: Proses Checkout

**User Story:** As a customer, I want to fill in my details and confirm my order, so that I can complete my purchase.

#### Acceptance Criteria

1. WHEN a customer clicks "Lanjut ke Checkout" from the Cart panel, THE Ordering_System SHALL display the Checkout_Form page.
2. THE Checkout_Form SHALL contain mandatory fields: customer name (text, max 100 characters), table number or delivery address (text, max 200 characters), and payment method selection (Tunai, Transfer Bank, QRIS).
3. WHEN a customer submits the Checkout_Form with any mandatory field left empty, THE Ordering_System SHALL display an inline validation error message below each empty field and prevent form submission.
4. WHEN a customer submits a Checkout_Form with all mandatory fields filled and at least 1 item in the Cart, THE Ordering_System SHALL display an Order_Summary modal containing order ID (generated from timestamp), ordered items list, total price, customer name, selected payment method, and a "Konfirmasi Pesanan" button.
5. WHEN a customer clicks "Konfirmasi Pesanan" in the Order_Summary modal, THE Cart_Manager SHALL clear all items from the Cart and from LocalStorage.
6. WHEN the order is confirmed, THE Ordering_System SHALL display a success confirmation screen containing the order ID and a success message (e.g., "Pesanan kamu berhasil diterima!").
7. WHEN a customer dismisses or cancels the Order_Summary modal without clicking "Konfirmasi Pesanan", THE Ordering_System SHALL close the modal and return the customer to the Checkout_Form with all previously entered data preserved.

---

### Requirement 6: Desain Visual dan Aksesibilitas

**User Story:** As a customer, I want a visually beautiful and accessible interface, so that I can use the website comfortably on any device.

#### Acceptance Criteria

1. THE Ordering_System SHALL apply a consistent matcha-themed color palette using green tones as primary, secondary, and background accent colors throughout all pages.
2. WHEN a customer hovers over an interactive element (button, input, card), THE Ordering_System SHALL apply a visible style transition that completes within 300ms.
3. THE Ordering_System SHALL display all content without horizontal scrolling or content overflow on viewport widths from 320px to 1440px, with all text readable and all interactive elements reachable without zooming.
4. THE Ordering_System SHALL apply glassmorphism effects when the browser supports the `backdrop-filter` CSS property; IF the browser does not support `backdrop-filter`, THEN THE Ordering_System SHALL apply a solid background with a minimum opacity of 80% as a fallback.
5. WHEN a screen reader focuses on an icon-only button (cart, close, increment, decrement), THE Ordering_System SHALL announce the button's purpose in human-readable text.
6. THE Ordering_System SHALL maintain a minimum color contrast ratio of 4.5:1 between text and background on all interactive components, in compliance with WCAG 2.1 Level AA.

---

### Requirement 7: Notifikasi Aksi Pengguna

**User Story:** As a customer, I want to receive instant feedback for my actions, so that I know my interactions were successful.

#### Acceptance Criteria

1. WHEN a Menu_Item is added to the Cart, THE Toast_Notification SHALL appear in the bottom-right corner of the screen with the message "[Item Name] ditambahkan ke keranjang", remain visible for 2500ms, then disappear with a fade-out animation completing in 300ms.
2. WHEN a Cart item is removed, THE Toast_Notification SHALL appear in the bottom-right corner of the screen with the message "[Item Name] dihapus dari keranjang", remain visible for 2000ms, then disappear with a fade-out animation completing in 300ms.
3. WHEN a customer confirms a valid order, THE Toast_Notification SHALL appear in the bottom-right corner of the screen with the order ID and a confirmation message (e.g., "Pesanan #[Order ID] berhasil dikonfirmasi!"), remain visible for 3000ms, then disappear with a fade-out animation completing in 300ms.
4. IF a Toast_Notification is already visible when a new notification is triggered, THEN THE Ordering_System SHALL add the new notification to a FIFO queue (maximum 5 pending notifications) and display it after the current one disappears.
5. IF the Toast_Notification queue reaches the maximum of 5 pending notifications and a new notification is triggered, THEN THE Ordering_System SHALL discard the new notification without displaying it.
