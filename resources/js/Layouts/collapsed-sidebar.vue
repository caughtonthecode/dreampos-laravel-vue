<template>
    <div class="sidebar collapsed-sidebar" id="collapsed-sidebar">
        <div class="sidebar-inner slimscroll">
            <div id="sidebar-menu-2" class="sidebar-menu sidebar-menu-three">
                <aside id="aside" class="ui-aside">
                    <ul class="tab nav nav-tabs" id="myTab" role="tablist">
                        <li class="nav-item" role="presentation">
                            <a
                                class="tablinks nav-link active"
                                href="#home"
                                id="home-tab"
                                data-bs-toggle="tab"
                                data-bs-target="#home"
                                role="tab"
                                aria-selected="true"
                            >
                                <img
                                    src="@/assets/img/icons/menu-icon.svg"
                                    alt=""
                                />
                            </a>
                        </li>
                        <li class="nav-item" role="presentation">
                            <a
                                class="tablinks nav-link"
                                href="#messages"
                                id="messages-tab"
                                data-bs-toggle="tab"
                                data-bs-target="#product"
                                role="tab"
                                aria-selected="false"
                            >
                                <img
                                    src="@/assets/img/icons/product.svg"
                                    alt=""
                                />
                            </a>
                        </li>
                        <li class="nav-item" role="presentation">
                            <a
                                class="tablinks nav-link"
                                href="#profile"
                                id="profile-tab"
                                data-bs-toggle="tab"
                                data-bs-target="#sales"
                                role="tab"
                                aria-selected="false"
                            >
                                <img
                                    src="@/assets/img/icons/sales1.svg"
                                    alt=""
                                />
                            </a>
                        </li>

                        <li class="nav-item" role="presentation">
                            <a
                                class="tablinks nav-link"
                                href="#report"
                                id="report-tab"
                                data-bs-toggle="tab"
                                data-bs-target="#purchase"
                                role="tab"
                                aria-selected="true"
                            >
                                <img
                                    src="@/assets/img/icons/purchase1.svg"
                                    alt=""
                                />
                            </a>
                        </li>
                        <li class="nav-item" role="presentation">
                            <a
                                class="tablinks nav-link"
                                href="#set"
                                id="set-tab"
                                data-bs-toggle="tab"
                                data-bs-target="#user"
                                role="tab"
                                aria-selected="true"
                            >
                                <img
                                    src="@/assets/img/icons/users1.svg"
                                    alt=""
                                />
                            </a>
                        </li>
                        <li class="nav-item" role="presentation">
                            <a
                                class="tablinks nav-link"
                                href="#set2"
                                id="set-tab2"
                                data-bs-toggle="tab"
                                data-bs-target="#employee"
                                role="tab"
                                aria-selected="true"
                            >
                                <img
                                    src="@/assets/img/icons/calendars.svg"
                                    alt=""
                                />
                            </a>
                        </li>
                        <li class="nav-item" role="presentation">
                            <a
                                class="tablinks nav-link"
                                href="#set3"
                                id="set-tab3"
                                data-bs-toggle="tab"
                                data-bs-target="#report"
                                role="tab"
                                aria-selected="true"
                            >
                                <img
                                    src="@/assets/img/icons/printer.svg"
                                    alt=""
                                />
                            </a>
                        </li>
                        <li class="nav-item" role="presentation">
                            <a
                                class="tablinks nav-link"
                                href="#set4"
                                id="set-tab4"
                                data-bs-toggle="tab"
                                data-bs-target="#document"
                                role="tab"
                                aria-selected="true"
                            >
                                <vue-feather type="user"></vue-feather>
                            </a>
                        </li>
                        <li class="nav-item" role="presentation">
                            <a
                                class="tablinks nav-link"
                                href="#set5"
                                id="set-tab6"
                                data-bs-toggle="tab"
                                data-bs-target="#permission"
                                role="tab"
                                aria-selected="true"
                            >
                                <vue-feather type="file-text"></vue-feather>
                            </a>
                        </li>
                        <li class="nav-item" role="presentation">
                            <a
                                class="tablinks nav-link"
                                href="#set6"
                                id="set-tab5"
                                data-bs-toggle="tab"
                                data-bs-target="#settings"
                                role="tab"
                                aria-selected="true"
                            >
                                <vue-feather type="settings"></vue-feather>
                            </a>
                        </li>
                    </ul>
                </aside>
                <div class="tab-content tab-content-four pt-2">
                    <ul
                        class="tab-pane active"
                        id="home"
                        aria-labelledby="home-tab"
                    >
                        <li class="submenu">
                            <a
                                href="#sidebarDashboard"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarDashboard"
                                :class="[
                                    isDashboardMenu ? 'active' : 'notactive',
                                    { subdrop: isDashboardMenuOpen },
                                ]"
                                v-on:click="
                                    isDashboardMenuOpen = !isDashboardMenuOpen
                                "
                            >
                                <span>Dashboard</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarDashboard"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/dashboard/admin-dashboard'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/dashboard/admin-dashboard"
                                        >Admin Dashboard</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/dashboard/sales-dashboard'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/dashboard/sales-dashboard"
                                        >Sales Dashboard</Link
                                    >
                                </li>
                            </ul>
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarApplication"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarApplication"
                                :class="[
                                    isApplicationMenu ? 'active' : 'notactive',
                                    { subdrop: isApplicationMenuOpen },
                                ]"
                                v-on:click="
                                    isApplicationMenuOpen =
                                        !isApplicationMenuOpen
                                "
                            >
                                <span>Application</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarApplication"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/application/chat'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/application/chat"
                                        >Chat</Link
                                    >
                                </li>
                                <li class="submenu submenu-two">
                                    <a href="javascript:void(0);"
                                        ><span>Call</span
                                        ><span
                                            class="menu-arrow inside-submenu"
                                        ></span
                                    ></a>
                                    <ul>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/call/video-call'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/call/video-call"
                                                >Video Call</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/call/audio-call'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/call/audio-call"
                                                >Audio Call</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/call/call-history'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/call/call-history"
                                                >Call History</Link
                                            >
                                        </li>
                                    </ul>
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/application/calendar'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/application/calendar"
                                        >Calendar</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/application/email'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/application/email"
                                        >Email</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/application/todo'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/application/todo"
                                        >To Do</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/application/notes'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/application/notes"
                                        >Notes</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/application/file-manager'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/application/file-manager"
                                        >File Manager</Link
                                    >
                                </li>
                            </ul>
                        </li>
                    </ul>
                    <ul
                        class="tab-pane"
                        id="product"
                        aria-labelledby="messages-tab"
                    >
                        <li>
                            <Link
                                :class="
                                    currentPath == '/inventory/product-list'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/inventory/product-list"
                                ><span>Products</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/inventory/add-product'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/inventory/add-product"
                                ><span>Create Product</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/inventory/expired-products'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/inventory/expired-products"
                                ><span>Expired Products</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/inventory/low-stocks'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/inventory/low-stocks"
                                ><span>Low Stocks</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/inventory/category-list'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/inventory/category-list"
                                ><span>Category</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/inventory/sub-categories'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/inventory/sub-categories"
                                ><span>Sub Category</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/inventory/brand-list'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/inventory/brand-list"
                                ><span>Brands</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/inventory/units'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/inventory/units"
                                ><span>Units</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath ==
                                    '/inventory/varriant-attributes'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/inventory/varriant-attributes"
                                ><span>Variant Attributes</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/inventory/warranty'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/inventory/warranty"
                                ><span>Warranties</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/inventory/barcode'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/inventory/barcode"
                                ><span>Print Barcode</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/inventory/qrcode'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/inventory/qrcode"
                                ><span>Print QR Code</span></Link
                            >
                        </li>
                    </ul>
                    <ul
                        class="tab-pane"
                        id="sales"
                        aria-labelledby="profile-tab"
                    >
                        <li>
                            <Link
                                :class="
                                    currentPath == '/sales/sales-list'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/sales/sales-list"
                                ><span>Sales</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/sales/invoice-report'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/sales/invoice-report"
                                ><span>Invoices</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/sales/sales-returns'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/sales/sales-returns"
                                ><span>Sales Return</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/sales/quotation-list'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/sales/quotation-list"
                                ><span>Quotation</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/sales/pos'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/sales/pos"
                                ><span>POS</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/coupons'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/coupons"
                                ><span>Coupons</span></Link
                            >
                        </li>
                    </ul>
                    <ul
                        class="tab-pane"
                        id="purchase"
                        aria-labelledby="report-tab"
                    >
                        <li>
                            <Link
                                :class="
                                    currentPath == '/purchases/purchase-list'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/purchases/purchase-list"
                                ><span>Purchases</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath ==
                                    '/purchases/purchase-order-report'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/purchases/purchase-order-report"
                                ><span>Purchase Order</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/purchases/purchase-returns'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/purchases/purchase-returns"
                                ><span>Purchase Return</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/stock/manage-stocks'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/stock/manage-stocks"
                                ><span>Manage Stock</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/stock/stock-adjustment'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/stock/stock-adjustment"
                                ><span>Stock Adjustment</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/stock/stock-transfer'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/stock/stock-transfer"
                                ><span>Stock Transfer</span></Link
                            >
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarExpenses"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarExpenses"
                                :class="[
                                    isExpensesMenu ? 'active' : 'notactive',
                                    { subdrop: isExpensesMenuOpen },
                                ]"
                                v-on:click="
                                    isExpensesMenuOpen = !isExpensesMenuOpen
                                "
                            >
                                <span>Expenses</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarExpenses"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/finance/expenses-list'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/finance/expenses-list"
                                        >Expenses</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/finance/expenses-category'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/finance/expenses-category"
                                        >Expense Category</Link
                                    >
                                </li>
                            </ul>
                        </li>
                    </ul>
                    <ul class="tab-pane" id="user" aria-labelledby="set-tab">
                        <li>
                            <Link
                                :class="
                                    currentPath == '/people/customers'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/people/customers"
                                ><span>Customers</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/people/suppliers'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/people/suppliers"
                                ><span>Suppliers</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/people/store-list'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/people/store-list"
                                ><span>Stores</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/people/warehouse'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/people/warehouse"
                                ><span>Warehouses</span></Link
                            >
                        </li>
                    </ul>
                    <ul
                        class="tab-pane"
                        id="employee"
                        aria-labelledby="set-tab2"
                    >
                        <li>
                            <Link
                                :class="
                                    currentPath == '/hrm/employees-grid'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/hrm/employees-grid"
                                ><span>Employees</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/hrm/department-grid'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/hrm/department-grid"
                                ><span>Departments</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/hrm/designation'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/hrm/designation"
                                ><span>Designation</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/hrm/shift'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/hrm/shift"
                                ><span>Shifts</span></Link
                            >
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarAttendence"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarAttendence"
                                :class="[
                                    isAttendenceMenu ? 'active' : 'notactive',
                                    { subdrop: isAttendenceMenuOpen },
                                ]"
                                v-on:click="
                                    isAttendenceMenuOpen = !isAttendenceMenuOpen
                                "
                            >
                                <span>Attendence</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarAttendence"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/hrm/attendance-employee'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/hrm/attendance-employee"
                                        >Employee Attendence</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/hrm/attendance-admin'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/hrm/attendance-admin"
                                        >Admin Attendence</Link
                                    >
                                </li>
                            </ul>
                        </li>

                        <li class="submenu">
                            <a
                                href="#sidebarLeaves"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarLeaves"
                                :class="[
                                    isLeavesMenu ? 'active' : 'notactive',
                                    { subdrop: isLeavesMenuOpen },
                                ]"
                                v-on:click="
                                    isLeavesMenuOpen = !isLeavesMenuOpen
                                "
                            >
                                <span>Leaves</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarLeaves"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/leaves/leaves-admin'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/leaves/leaves-admin"
                                        >Admin Leaves</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/leaves/leaves-employee'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/leaves/leaves-employee"
                                        >Employee Leaves</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/leaves/leave-types'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/leaves/leave-types"
                                        >Leave Types</Link
                                    >
                                </li>
                            </ul>
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/hrm/holidays'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/hrm/holidays"
                                ><span>Holidays</span></Link
                            >
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarPayroll"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarPayroll"
                                :class="[
                                    isPayrollMenu ? 'active' : 'notactive',
                                    { subdrop: isPayrollMenuOpen },
                                ]"
                                v-on:click="
                                    isPayrollMenuOpen = !isPayrollMenuOpen
                                "
                            >
                                <span>Payroll</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarPayroll"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/payroll/payroll-list'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/payroll/payroll-list"
                                        >Employee Salary</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/payroll/payslip'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/payroll/payslip"
                                        >Payslip</Link
                                    >
                                </li>
                            </ul>
                        </li>
                    </ul>
                    <ul class="tab-pane" id="report" aria-labelledby="set-tab3">
                        <li>
                            <Link
                                :class="
                                    currentPath == '/reports/sales-report'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/reports/sales-report"
                                ><span>Sales Report</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/reports/purchase-report'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/reports/purchase-report"
                                ><span>Purchase report</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/reports/inventory-report'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/reports/inventory-report"
                                ><span>Inventory Report</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/reports/invoice-report'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/reports/invoice-report"
                                ><span>Invoice Report</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/reports/supplier-report'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/reports/supplier-report"
                                ><span>Supplier Report</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/reports/customer-report'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/reports/customer-report"
                                ><span>Customer Report</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/reports/expense-report'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/reports/expense-report"
                                ><span>Expense Report</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/reports/income-report'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/reports/income-report"
                                ><span>Income Report</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/reports/tax-report'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/reports/tax-report"
                                ><span>Tax Report</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/reports/profit-and-loss'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/reports/profit-and-loss"
                                ><span>Profit & Loss</span></Link
                            >
                        </li>
                    </ul>
                    <ul
                        class="tab-pane"
                        id="permission"
                        aria-labelledby="set-tab4"
                    >
                        <li>
                            <Link
                                :class="
                                    currentPath == '/users/users-list'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/users/users-list"
                                ><span>Users</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/users/roles-permissions'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/users/roles-permissions"
                                ><span>Roles & Permissions</span></Link
                            >
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/users/delete-account'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/users/delete-account"
                                ><span>Delete Account Request</span></Link
                            >
                        </li>

                        <li class="submenu">
                            <a
                                href="#sidebarBaseUI"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarBaseUI"
                                :class="[
                                    isBaseUIMenu ? 'active' : 'notactive',
                                    { subdrop: isBaseUIMenuOpen },
                                ]"
                                v-on:click="
                                    isBaseUIMenuOpen = !isBaseUIMenuOpen
                                "
                            >
                                <span>Base UI</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarBaseUI"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-alerts'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-alerts"
                                        >Alerts</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/baseui/ui-accordion'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-accordion"
                                        >Accordion</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-avatar'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-avatar"
                                        >Avatar</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-badges'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-badges"
                                        >Badges</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-borders'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-borders"
                                        >Border</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-buttons'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-buttons"
                                        >Buttons</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/baseui/ui-buttons-group'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-buttons-group"
                                        >Button Group</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/baseui/ui-breadcrumb'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-breadcrumb"
                                        >Breadcrumb</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-cards'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-cards"
                                        >Card</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-carousel'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-carousel"
                                        >Carousel</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-colors'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-colors"
                                        >Colors</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/baseui/ui-dropdowns'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-dropdowns"
                                        >Dropdowns</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-grid'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-grid"
                                        >Grid</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-images'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-images"
                                        >Images</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-lightbox'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-lightbox"
                                        >Lightbox</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-media'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-media"
                                        >Media</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-modals'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-modals"
                                        >Modals</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/baseui/ui-offcanvas'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-offcanvas"
                                        >Offcanvas</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/baseui/ui-pagination'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-pagination"
                                        >Pagination</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-popovers'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-popovers"
                                        >Popovers</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-progress'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-progress"
                                        >Progress</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/baseui/ui-placeholders'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-placeholders"
                                        >Placeholders</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/baseui/ui-rangeslider'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-rangeslider"
                                        >Range Slider</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-spinner'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-spinner"
                                        >Spinner</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/baseui/ui-sweetalerts'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-sweetalerts"
                                        >Sweet Alerts</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-tooltips'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-tooltips"
                                        >Tooltips</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/baseui/ui-typography'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-typography"
                                        >Typography</Link
                                    >
                                </li>

                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/baseui/ui-video'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/baseui/ui-video"
                                        >Video</Link
                                    >
                                </li>
                            </ul>
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarAdvanced"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarAdvanced"
                                :class="[
                                    isAdvancedMenu ? 'active' : 'notactive',
                                    { subdrop: isAdvancedMenuOpen },
                                ]"
                                v-on:click="
                                    isAdvancedMenuOpen = !isAdvancedMenuOpen
                                "
                            >
                                <span>Advanced UI</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarAdvanced"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/advancedui/ui-ribbon'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/advancedui/ui-ribbon"
                                        >Ribbon</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/advancedui/ui-clipboard'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/advancedui/ui-clipboard"
                                        >Clipboard</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/advancedui/ui-drag-drop'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/advancedui/ui-drag-drop"
                                        >Drag & Drop</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/advancedui/ui-rating'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/advancedui/ui-rating"
                                        >Rating</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/advancedui/ui-text-editor'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/advancedui/ui-text-editor"
                                        >Text Editor</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/advancedui/ui-counter'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/advancedui/ui-counter"
                                        >Counter</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/advancedui/ui-scrollbar'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/advancedui/ui-scrollbar"
                                        >Scrollbar</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/advancedui/ui-stickynote'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/advancedui/ui-stickynote"
                                        >Sticky Note</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/advancedui/ui-timeline'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/advancedui/ui-timeline"
                                        >Timeline</Link
                                    >
                                </li>
                            </ul>
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarCharts"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarCharts"
                                :class="[
                                    isChartsMenu ? 'active' : 'notactive',
                                    { subdrop: isChartsMenuOpen },
                                ]"
                                v-on:click="
                                    isChartsMenuOpen = !isChartsMenuOpen
                                "
                            >
                                <span>Charts</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarCharts"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/charts/chart-apex'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/charts/chart-apex"
                                        >Apex Charts</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/charts/chart-c3'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/charts/chart-c3"
                                        >Chart C3</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/charts/chart-js'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/charts/chart-js"
                                        >Chart Js</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/charts/chart-morris'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/charts/chart-morris"
                                        >Morris Charts</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/charts/chart-flot'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/charts/chart-flot"
                                        >Flot Charts</Link
                                    >
                                </li>
                            </ul>
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarIcons"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarIcons"
                                :class="[
                                    isIconsMenu ? 'active' : 'notactive',
                                    { subdrop: isIconsMenuOpen },
                                ]"
                                v-on:click="isIconsMenuOpen = !isIconsMenuOpen"
                            >
                                <span>Icons</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarIcons"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/icons/icon-fontawesome'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/icons/icon-fontawesome"
                                        >Fontawesome Icons</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/icons/icon-feather'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/icons/icon-feather"
                                        >Feather Icons</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/icons/icon-ionic'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/icons/icon-ionic"
                                        >Ionic Icons</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/icons/icon-material'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/icons/icon-material"
                                        >Material Icons</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/icons/icon-pe7'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/icons/icon-pe7"
                                        >Pe7 Icons</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/icons/icon-simpleline'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/icons/icon-simpleline"
                                        >Simpleline Icons</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/icons/icon-themify'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/icons/icon-themify"
                                        >Themify Icons</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/icons/icon-weather'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/icons/icon-weather"
                                        >Weather Icons</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/icons/icon-typicon'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/icons/icon-typicon"
                                        >Typicon Icons</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/icons/icon-flag'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/icons/icon-flag"
                                        >Flag Icons</Link
                                    >
                                </li>
                            </ul>
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarForms"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarForms"
                                :class="[
                                    isFormsMenu ? 'active' : 'notactive',
                                    { subdrop: isFormsMenuOpen },
                                ]"
                                v-on:click="isFormsMenuOpen = !isFormsMenuOpen"
                            >
                                <span>Forms</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarForms"
                            >
                                <li class="submenu submenu-two">
                                    <a href="javascript:void(0);"
                                        >Form Elements<span
                                            class="menu-arrow inside-submenu"
                                        ></span
                                    ></a>
                                    <ul>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/forms/form-basic-inputs'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/forms/form-basic-inputs"
                                                >Basic Inputs</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/forms/form-checkbox-radios'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/forms/form-checkbox-radios"
                                                >Checkbox & Radios</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/forms/form-input-groups'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/forms/form-input-groups"
                                                >Input Groups</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/forms/form-grid-gutters'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/forms/form-grid-gutters"
                                                >Grid & Gutters</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/forms/form-select'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/forms/form-select"
                                                >Form Select</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/forms/form-mask'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/forms/form-mask"
                                                >Input Masks</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/forms/form-fileupload'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/forms/form-fileupload"
                                                >File Uploads</Link
                                            >
                                        </li>
                                    </ul>
                                </li>
                                <li class="submenu submenu-two">
                                    <a
                                        href="#sidebarLayouts"
                                        data-bs-toggle="collapse"
                                        role="button"
                                        aria-expanded="false"
                                        aria-controls="sidebarLayouts"
                                        :class="[
                                            isLayoutsMenu
                                                ? 'active'
                                                : 'notactive',
                                            { subdrop: isLayoutsMenuOpen },
                                        ]"
                                        v-on:click="
                                            isLayoutsMenuOpen =
                                                !isLayoutsMenuOpen
                                        "
                                    >
                                        <span> Layouts</span
                                        ><span
                                            class="menu-arrow inside-submenu"
                                        ></span
                                    ></a>
                                    <ul
                                        class="collapse menu-dropdown"
                                        id="sidebarLayouts"
                                    >
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/forms/form-horizontal'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/forms/form-horizontal"
                                                >Horizontal Form</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/forms/form-vertical'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/forms/form-vertical"
                                                >Vertical Form</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/forms/form-floating-labels'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/forms/form-floating-labels"
                                                >Floating Labels</Link
                                            >
                                        </li>
                                    </ul>
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/forms/form-validation'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/forms/form-validation"
                                        >Form Validation</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/forms/form-select2'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/forms/form-select2"
                                        >Select2</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/forms/form-wizard'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/forms/form-wizard"
                                        >Form Wizard</Link
                                    >
                                </li>
                            </ul>
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarTables"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarTables"
                                :class="[
                                    isTablesMenu ? 'active' : 'notactive',
                                    { subdrop: isTablesMenuOpen },
                                ]"
                                v-on:click="
                                    isTablesMenuOpen = !isTablesMenuOpen
                                "
                            >
                                <span>Tables</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarTables"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/tables/tables-basic'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/tables/tables-basic"
                                        >Basic Tables
                                    </Link>
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/tables/data-tables'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/tables/data-tables"
                                        >Data Table
                                    </Link>
                                </li>
                            </ul>
                        </li>
                    </ul>
                    <ul
                        class="tab-pane"
                        id="document"
                        aria-labelledby="set-tab5"
                    >
                        <li>
                            <Link
                                :class="
                                    currentPath == '/pages/profile'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/pages/profile"
                                ><span>Profile</span></Link
                            >
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarAuthentication"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarAuthentication"
                                :class="[
                                    isAuthenticationMenu
                                        ? 'active'
                                        : 'notactive',
                                    { subdrop: isAuthenticationMenuOpen },
                                ]"
                                v-on:click="
                                    isAuthenticationMenuOpen =
                                        !isAuthenticationMenuOpen
                                "
                            >
                                <span>Authentication</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarAuthentication"
                            >
                                <li class="submenu submenu-two">
                                    <a href="javascript:void(0);"
                                        >Login<span
                                            class="menu-arrow inside-submenu"
                                        ></span
                                    ></a>
                                    <ul>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath == '/'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/"
                                                >Cover</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/authentication/signin-2'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/authentication/signin-2"
                                                >Illustration</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/authentication/signin-3'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/authentication/signin-3"
                                                >Basic</Link
                                            >
                                        </li>
                                    </ul>
                                </li>
                                <li class="submenu submenu-two">
                                    <a href="javascript:void(0);"
                                        >Register<span
                                            class="menu-arrow inside-submenu"
                                        ></span
                                    ></a>
                                    <ul>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath == '/register'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/register"
                                                >Cover</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/authentication/register-2'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/authentication/register-2"
                                                >Illustration</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/authentication/register-3'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/authentication/register-3"
                                                >Basic</Link
                                            >
                                        </li>
                                    </ul>
                                </li>
                                <li class="submenu submenu-two">
                                    <a href="javascript:void(0);"
                                        >Forgot Password<span
                                            class="menu-arrow inside-submenu"
                                        ></span
                                    ></a>
                                    <ul>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/forgot-password'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/forgot-password"
                                                >Cover</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/authentication/forgot-password-2'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/authentication/forgot-password-2"
                                                >Illustration</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/authentication/forgot-password-3'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/authentication/forgot-password-3"
                                                >Basic</Link
                                            >
                                        </li>
                                    </ul>
                                </li>
                                <li class="submenu submenu-two">
                                    <a href="javascript:void(0);"
                                        >Reset Password<span
                                            class="menu-arrow inside-submenu"
                                        ></span
                                    ></a>
                                    <ul>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/reset-password'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/reset-password"
                                                >Cover</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/authentication/reset-password-2'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/authentication/reset-password-2"
                                                >Illustration</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/authentication/reset-password-3'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/authentication/reset-password-3"
                                                >Basic</Link
                                            >
                                        </li>
                                    </ul>
                                </li>
                                <li class="submenu submenu-two">
                                    <a href="javascript:void(0);"
                                        >Email Verification<span
                                            class="menu-arrow inside-submenu"
                                        ></span
                                    ></a>
                                    <ul>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/email-verification'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/email-verification"
                                                >Cover</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/authentication/email-verification-2'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/authentication/email-verification-2"
                                                >Illustration</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/authentication/email-verification-3'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/authentication/email-verification-3"
                                                >Basic</Link
                                            >
                                        </li>
                                    </ul>
                                </li>
                                <li class="submenu submenu-two">
                                    <a href="javascript:void(0);"
                                        >2 Step Verification<span
                                            class="menu-arrow inside-submenu"
                                        ></span
                                    ></a>
                                    <ul>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/two-step-verification'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/two-step-verification"
                                                >Cover</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/authentication/two-step-verification-2'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/authentication/two-step-verification-2"
                                                >Illustration</Link
                                            >
                                        </li>
                                        <li>
                                            <Link
                                                :class="
                                                    currentPath ==
                                                    '/authentication/two-step-verification-3'
                                                        ? 'active'
                                                        : 'notactive'
                                                "
                                                to="/authentication/two-step-verification-3"
                                                >Basic</Link
                                            >
                                        </li>
                                    </ul>
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/authentication/lock-screen'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/authentication/lock-screen"
                                        >Lock Screen</Link
                                    >
                                </li>
                            </ul>
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarError"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarError"
                                :class="[
                                    isErrorMenu ? 'active' : 'notactive',
                                    { subdrop: isErrorMenuOpen },
                                ]"
                                v-on:click="isErrorMenuOpen = !isErrorMenuOpen"
                            >
                                <span>Error Pages</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarError"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/error/error-404'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/error/error-404"
                                        >404 Error
                                    </Link>
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/error/error-500'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/error/error-500"
                                        >500 Error
                                    </Link>
                                </li>
                            </ul>
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarPlaces"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarPlaces"
                                :class="[
                                    isPlacesMenu ? 'active' : 'notactive',
                                    { subdrop: isPlacesMenuOpen },
                                ]"
                                v-on:click="
                                    isPlacesMenuOpen = !isPlacesMenuOpen
                                "
                            >
                                <span>Places</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarPlaces"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/places/countries'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/places/countries"
                                        >Countries</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/places/states'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/places/states"
                                        >States</Link
                                    >
                                </li>
                            </ul>
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/pages/blank-page'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/pages/blank-page"
                                ><span>Blank Page</span>
                            </Link>
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/pages/coming-soon'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/pages/coming-soon"
                                ><span>Coming Soon</span>
                            </Link>
                        </li>
                        <li>
                            <Link
                                :class="
                                    currentPath == '/pages/under-maintenance'
                                        ? 'active'
                                        : 'notactive'
                                "
                                to="/pages/under-maintenance"
                                ><span>Under Maintenance</span>
                            </Link>
                        </li>
                    </ul>
                    <ul
                        class="tab-pane"
                        id="settings"
                        aria-labelledby="set-tab6"
                    >
                        <li class="submenu">
                            <a
                                href="#sidebarGeneral"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarGeneral"
                                :class="[
                                    isGeneralMenu ? 'active' : 'notactive',
                                    { subdrop: isGeneralMenuOpen },
                                ]"
                                v-on:click="
                                    isGeneralMenuOpen = !isGeneralMenuOpen
                                "
                            >
                                <span>General Settings</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarGeneral"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/general-settings'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/general-settings"
                                        >Profile</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/security-settings'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/security-settings"
                                        >Security</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/notification'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/notification"
                                        >Notifications</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/connected-apps'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/connected-apps"
                                        >Connected Apps</Link
                                    >
                                </li>
                            </ul>
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarWebsite"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarWebsite"
                                :class="[
                                    isWebsiteMenu ? 'active' : 'notactive',
                                    { subdrop: isWebsiteMenuOpen },
                                ]"
                                v-on:click="
                                    isWebsiteMenuOpen = !isWebsiteMenuOpen
                                "
                            >
                                <span>Website Settings</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarWebsite"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/system-settings'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/system-settings"
                                        >System Settings</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/company-settings'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/company-settings"
                                        >Company Settings
                                    </Link>
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/localization-settings'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/localization-settings"
                                        >Localization</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/settings/prefixes'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/prefixes"
                                        >Prefixes</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/preference'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/preference"
                                        >Preference</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/appearance'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/appearance"
                                        >Appearance</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/social-authentication'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/social-authentication"
                                        >Social Authentication</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/language-settings'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/language-settings"
                                        >Language</Link
                                    >
                                </li>
                            </ul>
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarApp"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarApp"
                                :class="[
                                    isAppMenu ? 'active' : 'notactive',
                                    { subdrop: isAppMenuOpen },
                                ]"
                                v-on:click="isAppMenuOpen = !isAppMenuOpen"
                            >
                                <span>App Settings</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul class="collapse menu-dropdown" id="sidebarApp">
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/invoice-settings'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/invoice-settings"
                                        >Invoice</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/printer-settings'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/printer-settings"
                                        >Printer</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/pos-settings'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/pos-settings"
                                        >POS</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/custom-fields'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/custom-fields"
                                        >Custom Fields</Link
                                    >
                                </li>
                            </ul>
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarSystem"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarSystem"
                                :class="[
                                    isSystemMenu ? 'active' : 'notactive',
                                    { subdrop: isSystemMenuOpen },
                                ]"
                                v-on:click="
                                    isSystemMenuOpen = !isSystemMenuOpen
                                "
                            >
                                <span>System Settings</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarSystem"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/email-settings'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/email-settings"
                                        >Email</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/sms-gateway'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/sms-gateway"
                                        >SMS Gateways</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/otp-settings'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/otp-settings"
                                        >OTP</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/gdpr-settings'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/gdpr-settings"
                                        >GDPR Cookies</Link
                                    >
                                </li>
                            </ul>
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarFinancial"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarFinancial"
                                :class="[
                                    isFinancialMenu ? 'active' : 'notactive',
                                    { subdrop: isFinancialMenuOpen },
                                ]"
                                v-on:click="
                                    isFinancialMenuOpen = !isFinancialMenuOpen
                                "
                            >
                                <span>Financial Settings</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarFinancial"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/payment-gateway-settings'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/payment-gateway-settings"
                                        >Payment Gateway</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/bank-settings-grid'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/bank-settings-grid"
                                        >Bank Accounts</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath == '/settings/tax-rates'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/tax-rates"
                                        >Tax Rates</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/currency-settings'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/currency-settings"
                                        >Currencies</Link
                                    >
                                </li>
                            </ul>
                        </li>
                        <li class="submenu">
                            <a
                                href="#sidebarOther"
                                data-bs-toggle="collapse"
                                role="button"
                                aria-expanded="false"
                                aria-controls="sidebarOther"
                                :class="[
                                    isOtherMenu ? 'active' : 'notactive',
                                    { subdrop: isOtherMenuOpen },
                                ]"
                                v-on:click="isOtherMenuOpen = !isOtherMenuOpen"
                            >
                                <span>Other Settings</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul
                                class="collapse menu-dropdown"
                                id="sidebarOther"
                            >
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/storage-settings'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/storage-settings"
                                        >Storage</Link
                                    >
                                </li>
                                <li>
                                    <Link
                                        :class="
                                            currentPath ==
                                            '/settings/ban-ip-address'
                                                ? 'active'
                                                : 'notactive'
                                        "
                                        to="/settings/ban-ip-address"
                                        >Ban IP Address</Link
                                    >
                                </li>
                            </ul>
                        </li>
                        <li>
                            <a href="javascript:void(0);"
                                ><span>Documentation</span></a
                            >
                        </li>
                        <li>
                            <a href="javascript:void(0);"
                                ><span>Changelog v2.0.3</span></a
                            >
                        </li>
                        <li class="submenu">
                            <a href="javascript:void(0);"
                                ><span>Multi Level</span
                                ><span class="menu-arrow"></span
                            ></a>
                            <ul>
                                <li>
                                    <a href="javascript:void(0);">Level 1.1</a>
                                </li>
                                <li class="submenu submenu-two">
                                    <a href="javascript:void(0);"
                                        >Level 1.2<span
                                            class="menu-arrow inside-submenu"
                                        ></span
                                    ></a>
                                    <ul>
                                        <li>
                                            <a href="javascript:void(0);"
                                                >Level 2.1</a
                                            >
                                        </li>
                                        <li
                                            class="submenu submenu-two submenu-three"
                                        >
                                            <a href="javascript:void(0);"
                                                >Level 2.2<span
                                                    class="menu-arrow inside-submenu inside-submenu-two"
                                                ></span
                                            ></a>
                                            <ul>
                                                <li>
                                                    <a
                                                        href="javascript:void(0);"
                                                        >Level 3.1</a
                                                    >
                                                </li>
                                                <li>
                                                    <a
                                                        href="javascript:void(0);"
                                                        >Level 3.2</a
                                                    >
                                                </li>
                                            </ul>
                                        </li>
                                    </ul>
                                </li>
                            </ul>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </div>
</template>
<script>
export default {
    data() {
        return {
            isDashboardMenuOpen: false,
            isApplicationMenuOpen: false,
            isExpensesMenuOpen: false,
            isLeavesMenuOpen: false,
            isBaseUIMenuOpen: false,
            isAdvancedMenuOpen: false,
            isChartsMenuOpen: false,
            isIconsMenuOpen: false,
            isFormsMenuOpen: false,
            isLayoutsMenuOpen: false,
            isTablesMenuOpen: false,
            isErrorMenuOpen: false,
            isGeneralMenuOpen: false,
            isWebsiteMenuOpen: false,
            isSystemMenuOpen: false,
            isAuthenticationMenuOpen: false,
            isFinancialMenuOpen: false,
            isAppMenuOpen: false,
            isAttendenceMenuOpen: false,
            isOtherMenuOpen: false,
            isPayrollMenuOpen: false,
            isPlacesMenuOpen: false,
            activeClass: "active",
        };
    },
    computed: {
        currentPath() {
            return this.$route.name;
        },
        isDashboardMenu() {
            return (
                this.$route.name == "/dashboard/admin-dashboard" ||
                this.$route.name == "/dashboard/sales-dashboard"
            );
        },
        isApplicationMenu() {
            return (
                this.$route.name == "/call/video-call" ||
                this.$route.name == "/call/audio-call" ||
                this.$route.name == "/call/call-history" ||
                this.$route.name == "/calendar" ||
                this.$route.name == "/email" ||
                this.$route.name == "/todo" ||
                this.$route.name == "/notes" ||
                this.$route.name == "/files/file-manager"
            );
        },
        isExpensesMenu() {
            return (
                this.$route.name == "/finance/expenses-list" ||
                this.$route.name == "/finance/expenses-category"
            );
        },
        isLeavesMenu() {
            return (
                this.$route.name == "/leaves/leaves-admin" ||
                this.$route.name == "/leaves/leaves-employee" ||
                this.$route.name == "/leaves/leaves-admin"
            );
        },
        isBaseUIMenu() {
            return (
                this.$route.name == "/baseui/ui-alerts" ||
                this.$route.name == "/baseui/ui-accordion" ||
                this.$route.name == "/baseui/ui-avatar" ||
                this.$route.name == "/baseui/ui-badges" ||
                this.$route.name == "/baseui/ui-buttons" ||
                this.$route.name == "/baseui/ui-buttons-group" ||
                this.$route.name == "/baseui/ui-breadcrumb" ||
                this.$route.name == "/baseui/ui-cards" ||
                this.$route.name == "/baseui/ui-carousel" ||
                this.$route.name == "/baseui/ui-dropdowns" ||
                this.$route.name == "/baseui/ui-grid" ||
                this.$route.name == "/baseui/ui-images" ||
                this.$route.name == "/baseui/ui-lightbox" ||
                this.$route.name == "/baseui/ui-media" ||
                this.$route.name == "/baseui/ui-modals" ||
                this.$route.name == "/baseui/ui-offcanvas" ||
                this.$route.name == "/baseui/ui-pagination" ||
                this.$route.name == "/baseui/ui-popovers" ||
                this.$route.name == "/baseui/ui-progress" ||
                this.$route.name == "/baseui/ui-placeholders" ||
                this.$route.name == "/baseui/ui-rangeslider" ||
                this.$route.name == "/baseui/ui-spinner" ||
                this.$route.name == "/baseui/ui-sweetalerts" ||
                this.$route.name == "/baseui/ui-tooltips" ||
                this.$route.name == "/baseui/ui-typography" ||
                this.$route.name == "/baseui/ui-video"
            );
        },
        isAdvancedMenu() {
            return (
                this.$route.name == "/advancedui/ui-ribbon" ||
                this.$route.name == "/advancedui/ui-clipboard" ||
                this.$route.name == "/advancedui/ui-drag-drop" ||
                this.$route.name == "/advancedui/ui-rating" ||
                this.$route.name == "/advancedui/ui-text-editor" ||
                this.$route.name == "/advancedui/ui-counter" ||
                this.$route.name == "/advancedui/ui-scrollbar" ||
                this.$route.name == "/advancedui/ui-stickynote" ||
                this.$route.name == "/advancedui/ui-timeline"
            );
        },
        isChartsMenu() {
            return (
                this.$route.name == "/charts/chart-apex" ||
                this.$route.name == "/charts/chart-c3" ||
                this.$route.name == "/charts/chart-js" ||
                this.$route.name == "/charts/chart-morris" ||
                this.$route.name == "/charts/chart-flot"
            );
        },
        isIconsMenu() {
            return (
                this.$route.name == "/icons/icon-fontawesome" ||
                this.$route.name == "/icons/icon-ionic" ||
                this.$route.name == "/icons/icon-ionic" ||
                this.$route.name == "/icons/icon-material" ||
                this.$route.name == "/icons/icon-pe7" ||
                this.$route.name == "/icons/icon-simpleline" ||
                this.$route.name == "/icons/icon-themify" ||
                this.$route.name == "/icons/icon-weather" ||
                this.$route.name == "/icons/icon-typicon" ||
                this.$route.name == "/icons/icon-flag"
            );
        },
        isFormsMenu() {
            return (
                this.$route.name == "/forms/form-basic-inputs" ||
                this.$route.name == "/forms/form-checkbox-radios" ||
                this.$route.name == "/forms/form-input-groups" ||
                this.$route.name == "/forms/form-grid-gutters" ||
                this.$route.name == "/forms/form-select" ||
                this.$route.name == "/forms/form-mask" ||
                this.$route.name == "/forms/form-fileupload"
            );
        },
        isLayoutsMenu() {
            return (
                this.$route.name == "/forms/form-horizontal" ||
                this.$route.name == "/forms/form-vertical" ||
                this.$route.name == "/forms/form-floating-labels" ||
                this.$route.name == "/forms/form-validation" ||
                this.$route.name == "/forms/form-select2" ||
                this.$route.name == "/forms/form-wizard"
            );
        },
        isAuthenticationMenu() {
            return (
                this.$route.name == "/authentication/signin-2" ||
                this.$route.name == "/authentication/signin-3"
            );
        },
        isTablesMenu() {
            return (
                this.$route.name == "/tables/tables-basic" ||
                this.$route.name == "/tables/data-tables"
            );
        },
        isErrorMenu() {
            return (
                this.$route.name == "/error/error-404" ||
                this.$route.name == "/error/error-500"
            );
        },
        isPlacesMenu() {
            return (
                this.$route.name == "/places/counties" ||
                this.$route.name == "/places/states"
            );
        },
        isGeneralMenu() {
            return (
                this.$route.name == "/settings/general-settings" ||
                this.$route.name == "/settings/security-settings" ||
                this.$route.name == "/settings/notification" ||
                this.$route.name == "/settings/connected-apps"
            );
        },
        isWebsiteMenu() {
            return (
                this.$route.name == "/settings/system-settings" ||
                this.$route.name == "/settings/company-settings" ||
                this.$route.name == "/settings/localization-settings" ||
                this.$route.name == "/settings/prefixes" ||
                this.$route.name == "/settings/preference" ||
                this.$route.name == "/settings/appearance" ||
                this.$route.name == "/settings/social-authentication" ||
                this.$route.name == "/settings/language-settings"
            );
        },
        isAppMenu() {
            return (
                this.$route.name == "/settings/invoice-settings" ||
                this.$route.name == "/settings/printer-settings" ||
                this.$route.name == "/settings/pos-settings" ||
                this.$route.name == "/settings/custom-fields"
            );
        },
        isSystemMenu() {
            return (
                this.$route.name == "/settings/email-settings" ||
                this.$route.name == "/settings/sms-gateway" ||
                this.$route.name == "/settings/otp-settings" ||
                this.$route.name == "/settings/gdpr-fields"
            );
        },
        isFinancialMenu() {
            return (
                this.$route.name == "/settings/payment-gateway-settings" ||
                this.$route.name == "/settings/bank-settings-grid" ||
                this.$route.name == "/settings/tax-rates" ||
                this.$route.name == "/settings/currency-settings"
            );
        },
        isOtherMenu() {
            return (
                this.$route.name == "/settings/storage-settings" ||
                this.$route.name == "/settings/ban-ip-address"
            );
        },
        isAttendenceMenu() {
            return (
                this.$route.name == "/hrm/attendance-employee" ||
                this.$route.name == "/hrm/attendance-admin"
            );
        },
        isPayrollMenu() {
            return (
                this.$route.name == "/payroll/payroll-list" ||
                this.$route.name == "/payroll/payslip"
            );
        },
    },
};
</script>
