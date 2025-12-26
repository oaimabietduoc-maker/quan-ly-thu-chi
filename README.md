<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quản Lý Thu Chi Công Trình</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f7fa;
            color: #333;
            line-height: 1.6;
            padding: 20px;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        
        header {
            text-align: center;
            margin-bottom: 30px;
            padding: 20px;
            background: linear-gradient(135deg, #2c3e50, #4a6491);
            color: white;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        header h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
        }
        
        header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }
        
        .app-container {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 30px;
        }
        
        @media (max-width: 900px) {
            .app-container {
                grid-template-columns: 1fr;
            }
        }
        
        .form-section, .list-section {
            background-color: white;
            border-radius: 10px;
            padding: 25px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }
        
        .section-title {
            font-size: 1.5rem;
            color: #2c3e50;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid #4a6491;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #444;
        }
        
        input, select {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
            transition: border 0.3s;
        }
        
        input:focus, select:focus {
            border-color: #4a6491;
            outline: none;
        }
        
        .btn {
            display: inline-block;
            padding: 12px 25px;
            background-color: #4a6491;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: 600;
            transition: background-color 0.3s;
            margin-right: 10px;
        }
        
        .btn:hover {
            background-color: #2c3e50;
        }
        
        .btn-reset {
            background-color: #95a5a6;
        }
        
        .btn-reset:hover {
            background-color: #7f8c8d;
        }
        
        .transaction-type {
            display: flex;
            gap: 20px;
            margin-bottom: 20px;
        }
        
        .type-option {
            flex: 1;
            text-align: center;
            padding: 15px;
            border: 2px solid #ddd;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .type-option.active {
            border-color: #4a6491;
            background-color: rgba(74, 100, 145, 0.1);
        }
        
        .type-option i {
            font-size: 1.5rem;
            margin-bottom: 10px;
            display: block;
        }
        
        .income-option.active {
            color: #27ae60;
            border-color: #27ae60;
            background-color: rgba(39, 174, 96, 0.1);
        }
        
        .expense-option.active {
            color: #e74c3c;
            border-color: #e74c3c;
            background-color: rgba(231, 76, 60, 0.1);
        }
        
        .stats-section {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .stat-card {
            background-color: white;
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            text-align: center;
        }
        
        .stat-card.income {
            border-top: 5px solid #27ae60;
        }
        
        .stat-card.expense {
            border-top: 5px solid #e74c3c;
        }
        
        .stat-card.total {
            border-top: 5px solid #4a6491;
        }
        
        .stat-value {
            font-size: 2rem;
            font-weight: 700;
            margin: 10px 0;
        }
        
        .income .stat-value {
            color: #27ae60;
        }
        
        .expense .stat-value {
            color: #e74c3c;
        }
        
        .total .stat-value {
            color: #4a6491;
        }
        
        .filters {
            display: flex;
            gap: 15px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        
        .filter-group {
            flex: 1;
            min-width: 200px;
        }
        
        .transactions-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }
        
        .transactions-table th {
            background-color: #4a6491;
            color: white;
            padding: 15px;
            text-align: left;
        }
        
        .transactions-table td {
            padding: 15px;
            border-bottom: 1px solid #eee;
        }
        
        .transactions-table tr:hover {
            background-color: #f9f9f9;
        }
        
        .income-row {
            border-left: 4px solid #27ae60;
        }
        
        .expense-row {
            border-left: 4px solid #e74c3c;
        }
        
        .amount {
            font-weight: 600;
        }
        
        .income-amount {
            color: #27ae60;
        }
        
        .expense-amount {
            color: #e74c3c;
        }
        
        .action-buttons button {
            background: none;
            border: none;
            cursor: pointer;
            font-size: 1.1rem;
            margin-right: 10px;
            color: #7f8c8d;
            transition: color 0.3s;
        }
        
        .action-buttons button:hover {
            color: #4a6491;
        }
        
        .delete-btn:hover {
            color: #e74c3c !important;
        }
        
        .empty-message {
            text-align: center;
            padding: 40px;
            color: #7f8c8d;
            font-style: italic;
        }
        
        .project-summary {
            margin-top: 30px;
            padding: 20px;
            background-color: #f8f9fa;
            border-radius: 10px;
        }
        
        .project-summary h3 {
            margin-bottom: 15px;
            color: #2c3e50;
        }
        
        .project-item {
            display: flex;
            justify-content: space-between;
            padding: 10px 0;
            border-bottom: 1px dashed #ddd;
        }
        
        .project-item:last-child {
            border-bottom: none;
        }
        
        footer {
            text-align: center;
            margin-top: 40px;
            padding: 20px;
            color: #7f8c8d;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1><i class="fas fa-file-invoice-dollar"></i> Quản Lý Thu Chi Công Trình</h1>
            <p>Theo dõi thu chi theo ngày, công trình và tổng hợp chi tiết</p>
        </header>
        
        <div class="stats-section">
            <div class="stat-card income">
                <h3>Tổng Thu</h3>
                <div class="stat-value" id="total-income">0 VNĐ</div>
                <p>Tổng số tiền đã thu</p>
            </div>
            
            <div class="stat-card expense">
                <h3>Tổng Chi</h3>
                <div class="stat-value" id="total-expense">0 VNĐ</div>
                <p>Tổng số tiền đã chi</p>
            </div>
            
            <div class="stat-card total">
                <h3>Số Dư</h3>
                <div class="stat-value" id="total-balance">0 VNĐ</div>
                <p>Tổng thu - tổng chi</p>
            </div>
        </div>
        
        <div class="app-container">
            <div class="form-section">
                <h2 class="section-title">Thêm Giao Dịch Mới</h2>
                
                <div class="transaction-type">
                    <div class="type-option income-option active" data-type="income">
                        <i class="fas fa-money-bill-wave"></i>
                        <span>Khoản Thu</span>
                    </div>
                    <div class="type-option expense-option" data-type="expense">
                        <i class="fas fa-hand-holding-usd"></i>
                        <span>Khoản Chi</span>
                    </div>
                </div>
                
                <form id="transaction-form">
                    <div class="form-group">
                        <label for="date">Ngày thực hiện</label>
                        <input type="date" id="date" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="amount">Số tiền (VNĐ)</label>
                        <input type="number" id="amount" min="0" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="project">Công trình</label>
                        <input type="text" id="project" placeholder="Nhập tên công trình" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="description">Mô tả chi tiết</label>
                        <input type="text" id="description" placeholder="Nhập mô tả giao dịch" required>
                    </div>
                    
                    <div class="form-group">
                        <button type="submit" class="btn" id="submit-btn">
                            <i class="fas fa-plus-circle"></i> Thêm Giao Dịch
                        </button>
                        <button type="button" class="btn btn-reset" id="reset-btn">
                            <i class="fas fa-redo"></i> Đặt lại
                        </button>
                    </div>
                </form>
                
                <div class="project-summary">
                    <h3><i class="fas fa-chart-pie"></i> Tổng hợp theo công trình</h3>
                    <div id="project-list">
                        <!-- Danh sách tổng hợp sẽ hiển thị ở đây -->
                    </div>
                </div>
            </div>
            
            <div class="list-section">
                <h2 class="section-title">Danh sách Giao Dịch</h2>
                
                <div class="filters">
                    <div class="filter-group">
                        <label for="filter-project">Lọc theo công trình</label>
                        <select id="filter-project">
                            <option value="all">Tất cả công trình</option>
                        </select>
                    </div>
                    
                    <div class="filter-group">
                        <label for="filter-type">Lọc theo loại</label>
                        <select id="filter-type">
                            <option value="all">Tất cả loại</option>
                            <option value="income">Khoản thu</option>
                            <option value="expense">Khoản chi</option>
                        </select>
                    </div>
                    
                    <div class="filter-group">
                        <label for="filter-date">Lọc theo tháng</label>
                        <input type="month" id="filter-date">
                    </div>
                </div>
                
                <div class="table-container">
                    <table class="transactions-table">
                        <thead>
                            <tr>
                                <th>Ngày</th>
                                <th>Công trình</th>
                                <th>Mô tả</th>
                                <th>Loại</th>
                                <th>Số tiền</th>
                                <th>Thao tác</th>
                            </tr>
                        </thead>
                        <tbody id="transactions-body">
                            <!-- Dữ liệu giao dịch sẽ hiển thị ở đây -->
                            <tr>
                                <td colspan="6" class="empty-message">
                                    <i class="fas fa-clipboard-list fa-2x"></i>
                                    <p>Chưa có giao dịch nào. Hãy thêm giao dịch đầu tiên!</p>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
        
        <footer>
            <p>Ứng dụng Quản lý Thu Chi Công Trình &copy; 2023 - Theo dõi chi tiết thu chi hàng ngày</p>
        </footer>
    </div>

    <script>
        // Dữ liệu mẫu ban đầu
        let transactions = [
            {
                id: 1,
                date: '2023-10-15',
                amount: 50000000,
                project: 'Công trình A',
                description: 'Thanh toán đợt 1',
                type: 'income'
            },
            {
                id: 2,
                date: '2023-10-18',
                amount: 15000000,
                project: 'Công trình A',
                description: 'Mua vật liệu xây dựng',
                type: 'expense'
            },
            {
                id: 3,
                date: '2023-10-20',
                amount: 30000000,
                project: 'Công trình B',
                description: 'Thanh toán tiền nhân công',
                type: 'expense'
            },
            {
                id: 4,
                date: '2023-10-25',
                amount: 75000000,
                project: 'Công trình B',
                description: 'Nhận tiền đợt 2',
                type: 'income'
            }
        ];

        // Khởi tạo ứng dụng
        document.addEventListener('DOMContentLoaded', function() {
            // Cài đặt ngày mặc định là hôm nay
            const today = new Date().toISOString().split('T')[0];
            document.getElementById('date').value = today;
            
            // Cài đặt tháng mặc định cho bộ lọc
            const currentMonth = new Date().toISOString().slice(0, 7);
            document.getElementById('filter-date').value = currentMonth;
            
            // Tải dữ liệu
            loadTransactions();
            updateStats();
            updateProjectList();
            
            // Xử lý chọn loại giao dịch
            const typeOptions = document.querySelectorAll('.type-option');
            typeOptions.forEach(option => {
                option.addEventListener('click', function() {
                    typeOptions.forEach(opt => opt.classList.remove('active'));
                    this.classList.add('active');
                });
            });
            
            // Xử lý thêm giao dịch mới
            document.getElementById('transaction-form').addEventListener('submit', function(e) {
                e.preventDefault();
                addTransaction();
            });
            
            // Xử lý nút đặt lại
            document.getElementById('reset-btn').addEventListener('click', function() {
                document.getElementById('transaction-form').reset();
                document.getElementById('date').value = today;
                
                // Đặt lại loại giao dịch về "Thu"
                typeOptions.forEach(opt => opt.classList.remove('active'));
                document.querySelector('.income-option').classList.add('active');
            });
            
            // Xử lý bộ lọc
            document.getElementById('filter-project').addEventListener('change', loadTransactions);
            document.getElementById('filter-type').addEventListener('change', loadTransactions);
            document.getElementById('filter-date').addEventListener('change', loadTransactions);
        });

        // Hàm thêm giao dịch mới
        function addTransaction() {
            const date = document.getElementById('date').value;
            const amount = parseInt(document.getElementById('amount').value);
            const project = document.getElementById('project').value.trim();
            const description = document.getElementById('description').value.trim();
            const type = document.querySelector('.type-option.active').dataset.type;
            
            if (!date || !amount || !project || !description) {
                alert('Vui lòng điền đầy đủ thông tin!');
                return;
            }
            
            const newTransaction = {
                id: Date.now(), // Sử dụng timestamp làm ID duy nhất
                date,
                amount,
                project,
                description,
                type
            };
            
            transactions.push(newTransaction);
            
            // Reset form
            document.getElementById('transaction-form').reset();
            const today = new Date().toISOString().split('T')[0];
            document.getElementById('date').value = today;
            
            // Cập nhật giao diện
            loadTransactions();
            updateStats();
            updateProjectList();
            updateProjectFilter();
            
            alert('Đã thêm giao dịch thành công!');
        }

        // Hàm tải danh sách giao dịch
        function loadTransactions() {
            const filterProject = document.getElementById('filter-project').value;
            const filterType = document.getElementById('filter-type').value;
            const filterDate = document.getElementById('filter-date').value;
            
            let filteredTransactions = transactions;
            
            // Lọc theo công trình
            if (filterProject !== 'all') {
                filteredTransactions = filteredTransactions.filter(t => t.project === filterProject);
            }
            
            // Lọc theo loại
            if (filterType !== 'all') {
                filteredTransactions = filteredTransactions.filter(t => t.type === filterType);
            }
            
            // Lọc theo tháng
            if (filterDate) {
                filteredTransactions = filteredTransactions.filter(t => {
                    const transactionMonth = t.date.slice(0, 7); // Lấy phần YYYY-MM
                    return transactionMonth === filterDate;
                });
            }
            
            // Hiển thị danh sách
            const tbody = document.getElementById('transactions-body');
            
            if (filteredTransactions.length === 0) {
                tbody.innerHTML = `
                    <tr>
                        <td colspan="6" class="empty-message">
                            <i class="fas fa-clipboard-list fa-2x"></i>
                            <p>Không có giao dịch nào phù hợp với bộ lọc</p>
                        </td>
                    </tr>
                `;
                return;
            }
            
            // Sắp xếp theo ngày mới nhất
            filteredTransactions.sort((a, b) => new Date(b.date) - new Date(a.date));
            
            let html = '';
            filteredTransactions.forEach(transaction => {
                const formattedDate = new Date(transaction.date).toLocaleDateString('vi-VN');
                const formattedAmount = transaction.amount.toLocaleString('vi-VN') + ' VNĐ';
                const typeText = transaction.type === 'income' ? 'Thu' : 'Chi';
                
                html += `
                    <tr class="${transaction.type}-row">
                        <td>${formattedDate}</td>
                        <td>${transaction.project}</td>
                        <td>${transaction.description}</td>
                        <td><span class="type-badge ${transaction.type}">${typeText}</span></td>
                        <td class="amount ${transaction.type}-amount">${formattedAmount}</td>
                        <td class="action-buttons">
                            <button onclick="editTransaction(${transaction.id})" title="Sửa">
                                <i class="fas fa-edit"></i>
                            </button>
                            <button onclick="deleteTransaction(${transaction.id})" class="delete-btn" title="Xóa">
                                <i class="fas fa-trash-alt"></i>
                            </button>
                        </td>
                    </tr>
                `;
            });
            
            tbody.innerHTML = html;
        }

        // Hàm cập nhật thống kê
        function updateStats() {
            let totalIncome = 0;
            let totalExpense = 0;
            
            transactions.forEach(transaction => {
                if (transaction.type === 'income') {
                    totalIncome += transaction.amount;
                } else {
                    totalExpense += transaction.amount;
                }
            });
            
            const totalBalance = totalIncome - totalExpense;
            
            document.getElementById('total-income').textContent = totalIncome.toLocaleString('vi-VN') + ' VNĐ';
            document.getElementById('total-expense').textContent = totalExpense.toLocaleString('vi-VN') + ' VNĐ';
            document.getElementById('total-balance').textContent = totalBalance.toLocaleString('vi-VN') + ' VNĐ';
        }

        // Hàm cập nhật danh sách tổng hợp công trình
        function updateProjectList() {
            const projectSummary = {};
            
            // Tính tổng thu, chi cho từng công trình
            transactions.forEach(transaction => {
                if (!projectSummary[transaction.project]) {
                    projectSummary[transaction.project] = {
                        income: 0,
                        expense: 0
                    };
                }
                
                if (transaction.type === 'income') {
                    projectSummary[transaction.project].income += transaction.amount;
                } else {
                    projectSummary[transaction.project].expense += transaction.amount;
                }
            });
            
            // Hiển thị kết quả
            const projectListElement = document.getElementById('project-list');
            let html = '';
            
            for (const project in projectSummary) {
                const income = projectSummary[project].income;
                const expense = projectSummary[project].expense;
                const balance = income - expense;
                
                html += `
                    <div class="project-item">
                        <div>
                            <strong>${project}</strong><br>
                            <small>Thu: ${income.toLocaleString('vi-VN')} VNĐ | Chi: ${expense.toLocaleString('vi-VN')} VNĐ</small>
                        </div>
                        <div>
                            <strong>Còn lại: ${balance.toLocaleString('vi-VN')} VNĐ</strong>
                        </div>
                    </div>
                `;
            }
            
            projectListElement.innerHTML = html || '<p>Chưa có dữ liệu công trình</p>';
        }

        // Hàm cập nhật bộ lọc công trình
        function updateProjectFilter() {
            const projects = [...new Set(transactions.map(t => t.project))];
            const filterSelect = document.getElementById('filter-project');
            
            // Giữ lại option "Tất cả công trình"
            const allOption = filterSelect.querySelector('option[value="all"]');
            filterSelect.innerHTML = '';
            filterSelect.appendChild(allOption);
            
            // Thêm các công trình vào bộ lọc
            projects.forEach(project => {
                const option = document.createElement('option');
                option.value = project;
                option.textContent = project;
                filterSelect.appendChild(option);
            });
        }

        // Hàm xóa giao dịch
        function deleteTransaction(id) {
            if (confirm('Bạn có chắc chắn muốn xóa giao dịch này?')) {
                transactions = transactions.filter(t => t.id !== id);
                loadTransactions();
                updateStats();
                updateProjectList();
                updateProjectFilter();
            }
        }

        // Hàm sửa giao dịch
        function editTransaction(id) {
            const transaction = transactions.find(t => t.id === id);
            if (!transaction) return;
            
            // Điền thông tin vào form
            document.getElementById('date').value = transaction.date;
            document.getElementById('amount').value = transaction.amount;
            document.getElementById('project').value = transaction.project;
            document.getElementById('description').value = transaction.description;
            
            // Chọn đúng loại giao dịch
            const typeOptions = document.querySelectorAll('.type-option');
            typeOptions.forEach(opt => opt.classList.remove('active'));
            
            if (transaction.type === 'income') {
                document.querySelector('.income-option').classList.add('active');
            } else {
                document.querySelector('.expense-option').classList.add('active');
            }
            
            // Xóa giao dịch cũ và thay đổi text nút submit
            transactions = transactions.filter(t => t.id !== id);
            document.getElementById('submit-btn').innerHTML = '<i class="fas fa-save"></i> Cập nhật';
            
            // Thay đổi sự kiện submit tạm thời
            const form = document.getElementById('transaction-form');
            const originalSubmitHandler = form.onsubmit;
            
            form.onsubmit = function(e) {
                e.preventDefault();
                addTransaction();
                
                // Khôi phục lại nút và sự kiện ban đầu
                document.getElementById('submit-btn').innerHTML = '<i class="fas fa-plus-circle"></i> Thêm Giao Dịch';
                form.onsubmit = originalSubmitHandler;
            };
            
            // Cuộn đến form
            document.querySelector('.form-section').scrollIntoView({ behavior: 'smooth' });
        }
        
        // Khởi tạo bộ lọc công trình
        updateProjectFilter();
    </script>
</body>
</html>
