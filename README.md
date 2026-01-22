# Ticket1155 – Hệ thống vé sự kiện ERC1155 (Major 2)

Đây là smart contract **vé sự kiện** sử dụng chuẩn **ERC1155** được xây dựng cho đồ án **Major 2 – Đại học DNC** bởi _TranQuangVinh04_.

Contract chính: `Ticket1155` trong thư mục `contracts/tokenerc1155.sol`.

---

## Giới thiệu

`Ticket1155` cho phép:
- **Quản lý nhiều loại vé** trong một contract (VD: Vé Thường, VIP, VVIP) bằng ERC1155.
- **Cấu hình loại vé**: tên, số lượng tối đa (`maxSupply`), trạng thái đang bán (`isActive`).
- **Mua vé on-chain** thông qua hàm `buyTicket`.
- **Mint vé** cho organizer bằng hàm `createTicket`.
- **Gán staff** để hỗ trợ burn vé khi check-in sự kiện.
- **Burn vé** và thống kê số vé đã burn (`currentBurn`) để đối chiếu so với số vé phát hành.
- **Tạm dừng / mở bán lại** bằng `pause` / `unpause`.
- **Quản lý URI** metadata (base URI + tokenId hoặc URI riêng từng token).

Mục tiêu chính:
- **Hạn chế / ngăn chặn vé giả** trong các sự kiện âm nhạc, show diễn của nghệ sĩ.
- Dễ dàng tích hợp với frontend / backend để build hệ thống bán vé Web3.

---

## Cấu trúc dự án

- **`contracts/tokenerc1155.sol`**: Chứa contract `Ticket1155`.
- **`test/Ticket1155.test.ts`**: Bộ test dùng Hardhat + Mocha + Chai.
- **`scripts/deploy.ts`**: Script deploy contract và khởi tạo các loại vé mẫu (Thường, VIP, VVIP).
- **`img/`**: Hình ảnh vé dùng cho metadata.
- **`meta/`**: Các file metadata (ví dụ mapping với tokenId 1, 2, 3) để upload lên IPFS.
- **`hardhat.config.ts`**: Cấu hình Hardhat, compiler, network (Hardhat, Sepolia, …).

---

## Yêu cầu môi trường

- Node.js (khuyến nghị >= 18)
- npm hoặc yarn
- `git bash` hoặc terminal bất kỳ (trên Windows bạn đang dùng Git Bash là ổn).

---

## Cài đặt

Trong thư mục dự án:

```bash
npm install
```

---

## Lệnh cơ bản

- **Compile contract**

```bash
npm run compile
```

- **Chạy test**

```bash
npm test
```

- **Deploy local Hardhat network**

```bash
npx hardhat node         # (nếu muốn chạy node local)
npm run deploy           # deploy lên network mặc định (hardhat)
```

- **Deploy lên Sepolia**

Trong `hardhat.config.ts` đã cấu hình network `sepolia` (Infura + private key).  
Kiểm tra và **không commit private key/API key thật** lên repo public.

Chạy:

```bash
npm run deploy:sepolia
```

Sau khi deploy, script sẽ in ra:
- Địa chỉ contract
- Owner
- Base URI
- Thông tin các loại vé mẫu đã set (Thường, VIP, VVIP)

---

## Verify contract trên Etherscan

Sau khi deploy xong (ví dụ trên Sepolia), dùng:

```bash
npx hardhat verify --network sepolia <ĐỊA_CHỈ_CONTRACT>
```

Hoặc sử dụng script:

```bash
npm run verify:sepolia -- <ĐỊA_CHỈ_CONTRACT>
```

API key Etherscan được cấu hình trong `hardhat.config.ts` (`verify.etherscan.apiKey`).

---

## Chức năng chính của `Ticket1155`

- **Quản lý URI**
  - `setBaseURI(string newBaseURI)` – chỉ owner được gọi.
  - `setTokenURI(uint256 tokenId, string tokenURI)` – set URI riêng từng token.
  - `clearTokenURI(uint256 tokenId)` – xoá URI riêng, dùng lại base URI.

- **Quản lý loại vé (`TicketType`)**
  - `setTicketType(uint256 tokenId, string name, uint256 maxSupply, bool isActive)` – set / update thông tin loại vé.
  - `getTicketType(uint256 tokenId)` – xem chi tiết loại vé (name, maxSupply, currentSupply, isActive, currentBurn).
  - `canMint(uint256 tokenId, uint256 amount)` – kiểm tra có thể mint thêm hay không.

- **Mint & Mua vé**
  - `createTicket(uint256 id, uint256 amount)` – owner mint vé cho chính mình (thường dùng để chuẩn bị lượng vé bán).
  - `buyTicket(uint256 id)` – user mua vé. Hàm này:
    - Kiểm tra `ticketPrices[id]` (giá vé), nếu > 0 thì `msg.value` phải đúng giá.
    - Kiểm tra `maxSupply`, `isActive`, và `currentSupply - currentBurn`.

- **Burn vé & Staff**
  - `setStaff(address account, bool active)` – owner thêm/bỏ quyền staff.
  - `isStaff(address account)` – check một địa chỉ có phải staff không.
  - `burnTicket(address account, uint256 id, uint256 amount)` – cho phép:
    - Chính chủ vé
    - Operator đã được `setApprovalForAll`
    - Staff được chỉ định
    - …burn vé và cập nhật `currentBurn` (yêu cầu `amount > 1`).

- **Tạm dừng / tiếp tục**
  - `pause()` – owner tạm dừng, không cho mua vé.
  - `unpause()` – owner mở lại.

- **Rút tiền**
  - `withdraw(address payable to)` – owner rút toàn bộ ETH trong contract về địa chỉ `to`.

---

## Metadata & IPFS

- Base URI mặc định: được set trong constructor của `Ticket1155`, trỏ tới một folder IPFS.
- Với base URI dạng:

```text
https://.../ipfs/<CID>/
```

Thì URI từng token sẽ là:

```text
<baseURI><tokenId>
VD: <baseURI>1, <baseURI>2, <baseURI>3
```

- Thư mục `meta/` trong dự án có thể được dùng làm chỗ chứa các file JSON (1, 2, 3 tương ứng `tokenId`) trước khi upload lên IPFS.

---

## Ghi chú bảo mật

- **Không commit private key thật** vào repo public.  
- Khuyến nghị dùng biến môi trường (`.env`) để quản lý:
  - Private key
  - API key Infura / Alchemy
  - API key Etherscan
- Kiểm tra kỹ network trước khi deploy (testnet vs mainnet).

---

## Tác giả

- **Tên**: TranQuangVinh04  
- **Email**: `vinhtq04.dev@gmail.com`  
- **Mục đích**: Đồ án Major 2 – xây dựng hệ thống vé sự kiện on-chain, giúp hạn chế vé giả và minh bạch số lượng vé.