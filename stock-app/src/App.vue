
<template>
  <div class="app-shell">
    <!-- LOGIN -->
    <section v-if="!isLoggedIn" class="login-screen">
      <div class="login-card">
        <div class="brand-mark">FS</div>
        <p class="eyebrow">FOOD STOCK MANAGEMENT</p>
        <h1>ระบบจัดการวัตถุดิบ</h1>
        <p class="muted">ระบบบริหารสต็อกวัตถุดิบสำหรับ 3 สาขา</p>

<div class="login-datetime">
  <span>{{ currentDateText }}</span>
  <strong>{{ currentTimeText }}</strong>
</div>

        <form @submit.prevent="login" class="login-form">
          <label>ชื่อผู้ใช้งาน</label>
          <input v-model.trim="loginForm.username" placeholder="กรอกชื่อผู้ใช้งาน" required />

          <label>รหัสผ่าน</label>
          <input v-model="loginForm.password" type="password" placeholder="กรอกรหัสผ่าน" required />

          <template v-if="!isBossUsername">
            <label>เลือกสาขาที่ปฏิบัติงาน</label>
            <div class="branch-picker">
              <button
                v-for="branch in branches"
                :key="branch.id"
                type="button"
                class="branch-option"
                :class="{ selected: loginForm.branchId === branch.id }"
                @click="loginForm.branchId = branch.id"
              >
                <span class="branch-dot"></span>
                <strong>{{ branch.name }}</strong>
                <small>{{ branch.short }}</small>
              </button>
            </div>
          </template>

          <button class="btn btn-primary login-submit" type="submit">เข้าสู่ระบบ</button>
        </form>

        <div class="login-note">
          <strong>โหมดทดลองใช้งาน</strong>
          <p>พิมพ์ชื่อผู้ใช้ boss เพื่อเข้าใช้งานในสิทธิ์ Boss หรือใช้ชื่ออื่นเพื่อเข้าเป็นพนักงาน</p>
        </div>
      </div>
    </section>

    <!-- MAIN APP -->
    <div v-else class="workspace">
      <aside class="sidebar" :class="{ 'sidebar-open': mobileMenuOpen }">
        <div class="sidebar-brand">
          <div class="brand-mark small-mark">FS</div>
          <div>
            <strong>FOOD STOCK</strong>
            <small>MANAGEMENT SYSTEM</small>
          </div>
        </div>

        <div class="profile-box">
          <div class="avatar">{{ userInitial }}</div>
          <div class="profile-info">
            <strong>{{ loginForm.username }}</strong>
            <small>{{ isBoss ? 'Boss / Administrator' : currentBranch?.name }}</small>
          </div>
          <span class="status-dot"></span>
        </div>

        <p class="nav-heading">เมนูหลัก</p>
        <nav class="main-nav">
          <button
            v-for="item in navItems"
            :key="item.id"
            class="nav-item"
            :class="{ active: activePage === item.id }"
            @click="goTo(item.id)"
          >
            <span class="nav-icon">{{ item.icon }}</span>
            <span>{{ item.label }}</span>
          </button>
        </nav>

        <div class="sidebar-bottom">
          <div class="system-status">
            <span class="status-dot"></span>
            <div>
              <strong>ระบบพร้อมใช้งาน</strong>
              <small>Demo / Local Storage</small>
            </div>
          </div>
          <button class="logout-btn" @click="logout">↪ ออกจากระบบ</button>
        </div>
      </aside>

      <main class="main-area">
        <header class="topbar">
          <div class="topbar-left">
            <button class="mobile-menu-btn" @click="mobileMenuOpen = !mobileMenuOpen">☰</button>
            <div>
              <p class="eyebrow">FOOD STOCK MANAGEMENT</p>
              <h2>{{ pageTitle }}</h2>
            </div>
          </div>

          <div class="topbar-right">
            <template v-if="isBoss">
              <span class="branch-label">มุมมองสาขา</span>
              <select v-model="branchFilter" class="branch-filter">
                <option value="all">ภาพรวมทุกสาขา</option>
                <option v-for="branch in branches" :key="branch.id" :value="branch.id">
                  {{ branch.name }}
                </option>
              </select>
            </template>
            <div class="top-avatar">{{ userInitial }}</div>
            <div class="live-datetime">
  <span class="live-date">{{ currentDateText }}</span>
  <strong class="live-time">{{ currentTimeText }}</strong>
</div>
          </div>
        </header>

        <div class="content-area">
          <!-- DASHBOARD -->
          <section v-if="activePage === 'dashboard'">
            <div class="welcome-row">
              <div>
                <h3>ภาพรวมคลังวัตถุดิบ</h3>
                <p>ติดตามสถานะวัตถุดิบและการเคลื่อนไหวของสต็อก</p>
              </div>
              <span class="data-tag">{{ isBoss && branchFilter === 'all' ? 'ทุกสาขา' : currentViewBranchName }}</span>
            </div>

            <div class="stats-grid">
              <article class="stat-card">
                <div class="stat-top"><span>รายการวัตถุดิบ</span><span class="stat-icon purple">▤</span></div>
                <strong>{{ dashboardStats.totalItems }}</strong>
                <small>รายการในคลัง</small>
              </article>
              <article class="stat-card">
                <div class="stat-top"><span>มูลค่าสต็อกโดยประมาณ</span><span class="stat-icon blue">฿</span></div>
                <strong>{{ money(dashboardStats.stockValue) }}</strong>
                <small>คำนวณจากข้อมูลต้นทุนตัวอย่าง</small>
              </article>
              <article class="stat-card">
                <div class="stat-top"><span>รายการใกล้หมด</span><span class="stat-icon orange">!</span></div>
                <strong>{{ dashboardStats.lowStock }}</strong>
                <small>รายการที่ควรตรวจสอบ</small>
              </article>
            </div>

            <button
              type="button"
              class="low-stock-alert-banner"
              :class="{ 'is-clear': lowStockItems.length === 0 }"
              @click="goTo('low-stock')"
            >
              <span class="alert-banner-icon">{{ lowStockItems.length ? '!' : '✓' }}</span>
              <span class="alert-banner-copy">
                <strong>{{ lowStockItems.length ? 'มีวัตถุดิบต่ำกว่าจุดแจ้งเตือน' : 'สต็อกวัตถุดิบอยู่ในเกณฑ์ปกติ' }}</strong>
                <small>{{ lowStockItems.length ? 'คลิกเพื่อเปิดหน้ารายการแจ้งเตือนสต็อก' : 'ขณะนี้ยังไม่มีรายการที่ถึงเกณฑ์แจ้งเตือน' }}</small>
              </span>
              <span class="alert-banner-count">{{ lowStockItems.length }} <small>รายการ</small></span>
              <span class="alert-banner-arrow">{{ showLowStockOnDashboard ? 'ซ่อนรายการ ↑' : 'ดูรายการ ↓' }}</span>
            </button>

            <div class="dashboard-grid">
              <article class="panel chart-panel">
                <div class="panel-heading">
                  <div><h3>ปริมาณวัตถุดิบแยกตามสาขา</h3><p>จำนวนรายการวัตถุดิบในแต่ละสาขา</p></div>
                  <span class="panel-icon">▥</span>
                </div>
                <div class="bar-chart">
                  <div v-for="branch in chartBranches" :key="branch.id" class="bar-group">
                    <div class="bar-value">{{ branch.count }}</div>
                    <div class="bar-track">
                      <div class="bar-fill" :style="{ height: barHeight(branch.count) }"></div>
                    </div>
                    <small>{{ branch.short }}</small>
                  </div>
                </div>
              </article>

              <article class="panel category-panel">
                <div class="panel-heading">
                  <div><h3>สัดส่วนวัตถุดิบ</h3><p>แยกตามประเภทคลัง</p></div>
                </div>
                <div v-for="cat in categorySummary" :key="cat.id" class="category-progress">
                  <div class="progress-label"><span>{{ cat.label }}</span><strong>{{ cat.count }} รายการ</strong></div>
                  <div class="progress-track"><div :class="'progress-fill ' + cat.color" :style="{ width: cat.percent + '%' }"></div></div>
                </div>
              </article>
            </div>

            <article v-if="showLowStockOnDashboard" class="panel dashboard-low-stock-panel">
              <div class="panel-heading">
                <div><h3>รายการวัตถุดิบใกล้หมด</h3><p>แสดงเฉพาะรายการที่มีจำนวนคงเหลือเท่ากับหรือต่ำกว่าจุดแจ้งเตือน</p></div>
                <span class="low-stock-total">{{ lowStockItems.length }} รายการ</span>
              </div>
              <div class="table-wrap">
                <table>
                  <thead><tr><th>วัตถุดิบ</th><th>ประเภท</th><th>สาขา</th><th>คงเหลือ</th><th>จุดแจ้งเตือน</th><th>สถานะ</th></tr></thead>
                  <tbody>
                    <tr v-for="item in lowStockItems" :key="item.id">
                      <td><div class="product-cell"><div class="table-product-image"><img v-if="item.image" :src="item.image" :alt="item.name" /><span v-else>{{ productInitial(item.name) }}</span></div><strong>{{ item.name }}</strong></div></td>
                      <td>{{ categoryLabel(item.category) }}</td>
                      <td>{{ branchName(item.branchId) }}</td>
                      <td class="number-cell">{{ quantity(item.stock) }} {{ item.unit }}</td>
                      <td>{{ quantity(item.minStock) }} {{ item.unit }}</td>
                      <td><span class="status-pill" :class="stockStatus(item)">{{ stockStatusLabel(item) }}</span></td>
                    </tr>
                    <tr v-if="!lowStockItems.length"><td colspan="6" class="empty-cell">ยังไม่มีรายการใกล้หมด</td></tr>
                  </tbody>
                </table>
              </div>
            </article>
          </section>
          
<!-- LOW STOCK NOTIFICATIONS -->
<section v-else-if="activePage === 'low-stock'">
  <div class="page-intro low-stock-page-intro">
    <div>
      <h3>รายการแจ้งเตือนสต็อก</h3>
      <p>แสดงวัตถุดิบที่เหลือเท่ากับหรือต่ำกว่าจุดแจ้งเตือน รวมถึงสินค้าที่หมดสต็อกแล้ว</p>
    </div>
    <span class="low-stock-total">{{ lowStockItems.length }} รายการ</span>
  </div>

  <div class="panel low-stock-help">
    <span class="low-stock-help-icon">!</span>
    <p><strong>วิธีอ่านสถานะ:</strong> “ใกล้หมด” คือจำนวนคงเหลือมากกว่า 0 แต่ไม่เกินจุดแจ้งเตือน และ “หมดสต็อก” คือจำนวนคงเหลือเป็น 0 หรือน้อยกว่า</p>
  </div>

  <div class="panel table-panel">
    <div class="table-wrap">
      <table class="stock-table">
        <thead>
          <tr><th>วัตถุดิบ</th><th>ประเภท</th><th>สาขา</th><th>คงเหลือ</th><th>จุดแจ้งเตือน</th><th>สถานะ</th></tr>
        </thead>
        <tbody>
          <tr v-for="item in lowStockItems" :key="item.id" class="low-stock-row">
            <td>
              <div class="product-cell">
                <div class="table-product-image">
                  <img v-if="item.image" :src="item.image" :alt="item.name" />
                  <span v-else>{{ productInitial(item.name) }}</span>
                </div>
                <strong>{{ item.name }}</strong>
              </div>
            </td>
            <td>{{ categoryLabel(item.category) }}</td>
            <td>{{ branchName(item.branchId) }}</td>
            <td class="number-cell low-stock-number">{{ quantity(item.stock) }} {{ item.unit }}</td>
            <td>{{ quantity(item.minStock) }} {{ item.unit }}</td>
            <td><span class="status-pill" :class="stockStatus(item)">{{ stockStatusLabel(item) }}</span></td>
          </tr>
          <tr v-if="!lowStockItems.length">
            <td colspan="6" class="empty-cell">ยังไม่มีวัตถุดิบที่ใกล้หมดหรือหมดสต็อก</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</section>

<!-- INGREDIENT LIST -->
<section v-else-if="activePage === 'ingredients'">
  <div class="panel table-panel">
    <div class="table-wrap">
      <table class="stock-table">
        <thead>
          <tr>
            <th class="image-column">รูปสินค้า</th>
            <th class="name-column">ชื่อวัตถุดิบ</th>
            <th>รหัสสินค้า</th>
            <th>หน่วย</th>
            <th>จำนวนคงเหลือ</th>
            <th>สถานะ</th>
            <th>เบิกสต็อก / ย้อนกลับ / จัดการ</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="item in filteredProducts" :key="item.id">
            <td class="image-column">
              <div class="table-product-image">
                <img
                  v-if="item.image"
                  :src="item.image"
                  :alt="item.name"
                />
                <span v-else>{{ item.name.slice(0, 1) }}</span>
              </div>
            </td>

            <td class="name-column">
              <button type="button" class="product-name-trigger" @click="openEditProduct(item)" :aria-label="`แก้ไขข้อมูล ${item.name}`">
                {{ item.name }}
              </button>
            </td>

            <td class="muted-text">{{ item.code }}</td>

            <td>{{ item.unit }}</td>

            <td class="number-cell">
              {{ quantity(item.stock) }}
            </td>

            <td>
              <span
                class="status-pill"
                :class="stockStatus(item)"
              >
                {{ stockStatusLabel(item) }}
              </span>
            </td>

            <td>
              <div class="stock-action-group">
                <button type="button" class="quick-withdraw-btn" :disabled="item.stock < 1" @click.stop="quickWithdraw(item)">
                  − เบิกสต็อก
                </button>
                <button type="button" class="quick-undo-btn" :disabled="!(quickWithdrawCounts[item.id] > 0)" @click.stop="undoQuickWithdraw(item)" :title="`กดย้อนกลับได้อีก ${quickWithdrawCounts[item.id] || 0} ${item.unit}`">
                  ↶ {{ quickWithdrawCounts[item.id] || 0 }}
                </button>
              </div>
            </td>
          </tr>

          <tr v-if="!filteredProducts.length">
            <td colspan="7" class="empty-cell">
              ไม่พบข้อมูลวัตถุดิบ
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</section>


          <!-- RECEIVE -->
          <section v-else-if="activePage === 'receive'">
            <div class="page-intro"><div><h3>เพิ่มสต็อกวัตถุดิบ</h3><p>บันทึกรับเข้าเพื่อเพิ่มจำนวนคงเหลือในคลัง</p></div></div>
            <div class="form-layout">
              <form class="panel action-form" @submit.prevent="submitReceive">
                <h3>รายละเอียดการเพิ่มสต็อก</h3>
                <div class="form-grid">
                  <div class="field full-field">
                    <label>ประเภทวัตถุดิบ</label>
                    <select v-model="receiveForm.category" @change="receiveForm.productId = ''">
                      <option value="meat">เนื้อสัตว์</option>
                      <option value="vegetable">ผัก</option>
                      <option value="sauce">ซอส / น้ำจิ้ม</option>
                    </select>
                  </div>
                  <div class="field full-field">
                    <label>เลือกรายการวัตถุดิบ</label>
                    <select v-model="receiveForm.productId" required>
                      <option value="">เลือกวัตถุดิบ</option>
                      <option v-for="item in receiveProducts" :key="item.id" :value="item.id">{{ item.name }}</option>
                    </select>
                  </div>
                  <div v-if="selectedReceiveProduct" class="field full-field">
                    <div class="selected-product-preview">
                      <div class="selected-product-image">
                        <img v-if="selectedReceiveProduct.image" :src="selectedReceiveProduct.image" :alt="selectedReceiveProduct.name" />
                        <span v-else>{{ productInitial(selectedReceiveProduct.name) }}</span>
                      </div>
                      <div class="selected-product-details">
                        <strong>{{ selectedReceiveProduct.name }}</strong>
                        <span>{{ categoryLabel(selectedReceiveProduct.category) }} · {{ branchName(selectedReceiveProduct.branchId) }}</span>
                        <small>หน่วยนับ: {{ selectedReceiveProduct.unit }}</small>
                      </div>
                    </div>
                  </div>
                  <div class="field">
                    <label>จำนวนคงเหลือปัจจุบัน</label>
                    <input :value="selectedReceiveProduct ? quantity(selectedReceiveProduct.stock) + ' ' + selectedReceiveProduct.unit : '-'" disabled />
                  </div>
                  <div class="field">
                    <label>จำนวนที่รับเข้า</label>
                    <input v-model.number="receiveForm.quantity" type="number" min="0.001" step="0.001" required placeholder="0.00" />
                  </div>
                  <div class="field full-field">
                    <label>หมายเหตุ</label>
                    <textarea v-model.trim="receiveForm.note" rows="3" placeholder="ระบุรายละเอียดเพิ่มเติม (ถ้ามี)"></textarea>
                  </div>
                </div>
                <button class="btn btn-primary form-submit" type="submit">บันทึกเพิ่มสต็อก</button>
              </form>
              <aside class="panel side-info">
                <div class="info-symbol receive-symbol">＋</div>
                <h3>การรับเข้าสต็อก</h3>
                <ul>
                  <li>เลือกประเภทและรายการวัตถุดิบให้ถูกต้อง</li>
                  <li>ระบบจะบวกจำนวนเข้าสต็อกของรายการนั้น</li>
                  <li>บันทึกผู้เพิ่มสต็อกและเวลาทำรายการอัตโนมัติ</li>
                  <li>ประวัติรับเข้าจะแสดงในหน้าประวัติรายการ</li>
                </ul>
              </aside>
            </div>
          </section>

          <!-- CATEGORY STOCK -->
          <section v-else-if="['meat', 'vegetable', 'sauce'].includes(activePage)">
            <div class="page-intro">
              <div>
                <h3>{{ categoryLabel(activePage) }}</h3>
                <p>แสดงรายการและจำนวนคงเหลือเท่านั้น</p>
              </div>
              <span class="count-chip">{{ categoryProducts.length }} รายการ</span>
            </div>

            <div class="toolbar">
              <input
                v-model="searchText"
                class="search-input"
                placeholder="ค้นหาวัตถุดิบ..."
              />
            </div>

            <div class="stock-card-grid">
              <article
                v-for="item in categoryProducts"
                :key="item.id"
                class="stock-item-card"
              >
                <div class="stock-card-top">
                  <div class="product-thumb large-thumb">
                    <img v-if="item.image" :src="item.image" :alt="item.name" />
                    <span v-else>{{ item.name.slice(0, 1) }}</span>
                  </div>
                  <span class="status-pill" :class="stockStatus(item)">
                    {{ stockStatusLabel(item) }}
                  </span>
                </div>

                <h4><button type="button" class="product-name-trigger card-name-trigger" @click="openEditProduct(item)">{{ item.name }}</button></h4>
                <p>{{ branchName(item.branchId) }}</p>

                <div class="stock-amount">
                  <strong>{{ quantity(item.stock) }}</strong>
                  <span>{{ item.unit }}</span>
                </div>

                <div class="stock-card-bottom">
                  <span>จุดแจ้งเตือน</span>
                  <strong>{{ quantity(item.minStock) }} {{ item.unit }}</strong>
                </div>

              </article>

              <div v-if="!categoryProducts.length" class="empty-card">
                ไม่พบข้อมูลวัตถุดิบ
              </div>
            </div>
          </section>

          <!-- HISTORY -->
          <section v-else-if="activePage === 'history'">
            <div class="page-intro"><div><h3>ประวัติรายการ</h3><p>ประวัติการเบิกและการเพิ่มสต็อกวัตถุดิบ</p></div><span class="count-chip">{{ filteredLogs.length }} รายการ</span></div>
            <div class="toolbar">
              <input v-model="searchText" class="search-input" placeholder="ค้นหาวัตถุดิบหรือผู้ทำรายการ..." />
              <select v-model="historyType" class="filter-select">
                <option value="all">ทุกประเภทการทำรายการ</option>
                <option value="receive">เพิ่มสต็อก</option>
                <option value="withdraw">เบิกวัตถุดิบ</option>
              </select>
            </div>
            <div class="panel table-panel">
              <div class="table-wrap">
                <table>
                  <thead><tr><th>วันที่ / เวลา</th><th>รายการ</th><th>ประเภท</th><th>สาขา</th><th>จำนวน</th><th>ผู้ทำรายการ</th><th>หมายเหตุ</th></tr></thead>
                  <tbody>
                    <tr v-for="log in filteredLogs" :key="log.key">
                      <td>{{ dateTime(log.createdAt) }}</td>
                      <td><strong>{{ log.productName }}</strong><small class="history-count">รวม {{ log.entries }} รายการ</small></td>
                      <td><span class="status-pill" :class="log.type === 'receive' ? 'success' : 'info'">{{ log.type === 'receive' ? 'เพิ่มสต็อก' : 'เบิกวัตถุดิบ' }}</span></td>
                      <td>{{ branchName(log.branchId) }}</td>
                      <td :class="log.type === 'receive' ? 'positive-number' : 'negative-number'">{{ log.type === 'receive' ? '+' : '-' }}{{ quantity(log.quantity) }} {{ log.unit }}</td>
                      <td>{{ log.username }}</td>
                      <td>{{ log.entries > 1 ? 'รวมยอดรายการชนิดเดียวกัน' : (log.note || '-') }}</td>
                    </tr>
                    <tr v-if="!filteredLogs.length"><td colspan="7" class="empty-cell">ยังไม่มีประวัติรายการ</td></tr>
                  </tbody>
                </table>
              </div>
            </div>
          </section>

          <!-- SALES -->
          <section v-else-if="activePage === 'sales'">
            <div class="page-intro"><div><h3>รายงานยอดขาย</h3><p>บันทึกและตรวจสอบยอดขายจริงจาก POS หรือการกรอกข้อมูล</p></div><button class="btn btn-primary" @click="openSalesModal">＋ บันทึกยอดขาย</button></div>
            <div class="stats-grid sales-stats">
              <article class="stat-card"><div class="stat-top"><span>ยอดขายรวม</span><span class="stat-icon blue">฿</span></div><strong>{{ money(totalSales) }}</strong><small>จากข้อมูลยอดขายที่บันทึก</small></article>
              <article class="stat-card"><div class="stat-top"><span>จำนวนรายการ</span><span class="stat-icon purple">▤</span></div><strong>{{ filteredSales.length }}</strong><small>รายการขาย</small></article>
              <article class="stat-card"><div class="stat-top"><span>ยอดขายเฉลี่ย</span><span class="stat-icon orange">↗</span></div><strong>{{ money(averageSales) }}</strong><small>เฉลี่ยต่อรายการ</small></article>
            </div>
            <div class="panel table-panel">
              <div class="panel-heading"><div><h3>รายการยอดขาย</h3><p>ข้อมูลยอดขายแยกจากระบบเบิกวัตถุดิบ</p></div></div>
              <div class="table-wrap">
                <table>
                  <thead><tr><th>วันที่</th><th>สาขา</th><th>ยอดขาย</th><th>ช่องทาง</th><th>ผู้บันทึก</th><th>หมายเหตุ</th></tr></thead>
                  <tbody>
                    <tr v-for="sale in filteredSales" :key="sale.id">
                      <td>{{ dateTime(sale.createdAt) }}</td>
                      <td>{{ branchName(sale.branchId) }}</td>
                      <td class="number-cell"><strong>{{ money(sale.amount) }}</strong></td>
                      <td>{{ sale.source }}</td>
                      <td>{{ sale.username }}</td>
                      <td>{{ sale.note || '-' }}</td>
                    </tr>
                    <tr v-if="!filteredSales.length"><td colspan="6" class="empty-cell">ยังไม่มีข้อมูลยอดขาย กรุณาบันทึกยอดขายจริง</td></tr>
                  </tbody>
                </table>
              </div>
            </div>
            <p class="report-note">หมายเหตุ: ยอดขายในหน้านี้ไม่ได้คำนวณจากยอดเบิกวัตถุดิบ ต้องนำเข้าจาก POS หรือกรอกยอดขายจริงเท่านั้น</p>
          </section>
        </div>
      </main>
    </div>

    <!-- SALES MODAL -->
     <!-- EDIT PRODUCT MODAL -->
<div v-if="showEditModal" class="modal-backdrop" @click.self="showEditModal = false">
  <form class="modal-card edit-product-modal" @submit.prevent="saveProductEdit">
    <div class="modal-heading">
      <div>
        <h3>แก้ไขข้อมูลวัตถุดิบ</h3>
        <p>ปรับเปลี่ยนรูปภาพและรายละเอียดสินค้า</p>
      </div>
      <button type="button" class="close-btn" @click="showEditModal = false">×</button>
    </div>

    <div class="image-upload-area">
      <div class="image-preview">
        <img v-if="editForm.image" :src="editForm.image" alt="รูปวัตถุดิบ" />
        <span v-else>{{ editForm.name?.slice(0, 1) || '＋' }}</span>
      </div>
      <div class="image-upload-info">
        <strong>รูปภาพวัตถุดิบ</strong>
        <small>ถ้าใช้โทรศัพท์ สามารถเปิดกล้องถ่ายรูปสินค้าได้ หรือเลือกรูปจากอัลบั้ม</small>
        <label class="upload-image-btn camera-upload-btn">
          <input type="file" accept="image/*" capture="environment" @change="onImageSelected" />
          <span>📷 เปิดกล้องถ่ายรูป</span>
        </label>
        <label class="upload-image-btn gallery-upload-btn">
          <input type="file" accept="image/*" @change="onImageSelected" />
          <span>▧ เลือกจากอัลบั้ม</span>
        </label>
        <button
          v-if="editForm.image"
          type="button"
          class="remove-image-btn"
          @click="editForm.image = ''"
        >
          ลบรูปภาพ
        </button>
      </div>
    </div>

    <div class="field">
      <label>ชื่อวัตถุดิบ</label>
      <input v-model.trim="editForm.name" required placeholder="ชื่อวัตถุดิบ" />
    </div>

    <div class="form-grid">
      <div class="field">
        <label>รหัสสินค้า</label>
        <input v-model.trim="editForm.code" placeholder="รหัสสินค้า" />
      </div>
      <div class="field">
        <label>ประเภทวัตถุดิบ</label>
        <select v-model="editForm.category" @change="editForm.unit = categoryUnit(editForm.category)">
          <option value="meat">เนื้อสัตว์</option>
          <option value="vegetable">ผัก</option>
          <option value="sauce">ซอส / น้ำจิ้ม</option>
        </select>
      </div>
      <div class="field">
        <label>จุดแจ้งเตือนสต็อก</label>
        <input v-model.number="editForm.minStock" type="number" min="0" step="0.001" />
        <small class="field-hint">แจ้งเตือนเมื่อคงเหลือเท่ากับหรือต่ำกว่าจำนวนนี้ (กำหนดแยกแต่ละวัตถุดิบ)</small>
      </div>
    </div>

    <div class="locked-stock-info">
      <div>
        <strong>จำนวนคงเหลือปัจจุบัน</strong>
        <small>ไม่สามารถแก้ไขจากหน้านี้ได้</small>
      </div>
      <span>{{ quantity(editForm.stock) }} {{ editForm.unit }}</span>
    </div>

    <div class="modal-actions">
      <button type="button" class="btn btn-cancel" @click="showEditModal = false">
        ยกเลิก
      </button>
      <button type="submit" class="btn btn-primary">
        บันทึกข้อมูล
      </button>
    </div>
  </form>
</div>


    <div v-if="showSalesModal" class="modal-backdrop" @click.self="showSalesModal = false">
      <form class="modal-card" @submit.prevent="submitSale">
        <div class="modal-heading"><div><h3>บันทึกยอดขาย</h3><p>บันทึกยอดขายจริงของสาขา</p></div><button type="button" class="close-btn" @click="showSalesModal = false">×</button></div>
        <div class="field">
          <label>สาขา</label>
          <select v-model="salesForm.branchId" required :disabled="!isBoss">
            <option v-for="branch in availableBranches" :key="branch.id" :value="branch.id">{{ branch.name }}</option>
          </select>
        </div>
        <div class="field">
          <label>ยอดขาย (บาท)</label>
          <input v-model.number="salesForm.amount" type="number" min="0.01" step="0.01" required placeholder="0.00" />
        </div>
        <div class="field">
          <label>แหล่งข้อมูล</label>
          <select v-model="salesForm.source"><option>POS</option><option>กรอกข้อมูลเอง</option></select>
        </div>
        <div class="field">
          <label>หมายเหตุ</label>
          <textarea v-model.trim="salesForm.note" rows="2" placeholder="หมายเหตุ (ถ้ามี)"></textarea>
        </div>
        <button class="btn btn-primary form-submit" type="submit">บันทึกยอดขาย</button>
      </form>
    </div>

    <Transition name="toast">
      <div v-if="toast.message" class="toast-message" :class="toast.type">{{ toast.message }}</div>
    </Transition>
  </div>
</template>

<script setup>
import {
  computed,
  reactive,
  ref,
  watch,
  onMounted,
  onUnmounted
} from 'vue'

const STORAGE_KEY = 'food_stock_system_demo_v1'

const branches = [
  { id: 'branch1', name: 'สาขา 1', short: 'BRANCH 01' },
  { id: 'branch2', name: 'สาขา 2', short: 'BRANCH 02' },
  { id: 'branch3', name: 'สาขา 3', short: 'BRANCH 03' }
]

// กำหนดหน่วยนับอัตโนมัติตามประเภทวัตถุดิบ
const categoryUnit = category => category === 'sauce' ? 'ลิตร' : 'กิโลกรัม'

const sampleItems = [
  ['หมูสามชั้น', 'meat', 'kg', 18, 5, 155],
  ['สันคอหมู', 'meat', 'kg', 12, 4, 145],
  ['เนื้อวัว', 'meat', 'kg', 8, 3, 260],
  ['อกไก่', 'meat', 'kg', 15, 5, 95],
  ['ปีกไก่', 'meat', 'kg', 10, 3, 110],
  ['กุ้งสด', 'meat', 'kg', 6, 2, 240],
  ['ปลาหมึก', 'meat', 'kg', 7, 2, 180],
  ['ลูกชิ้นหมู', 'meat', 'kg', 9, 3, 120],
  ['ไส้กรอก', 'meat', 'kg', 8, 3, 130],
  ['เบคอน', 'meat', 'kg', 5, 2, 220],
  ['ผักกาดขาว', 'vegetable', 'kg', 10, 3, 35],
  ['ผักบุ้ง', 'vegetable', 'kg', 7, 2, 30],
  ['กะหล่ำปลี', 'vegetable', 'kg', 12, 3, 28],
  ['แครอท', 'vegetable', 'kg', 8, 2, 35],
  ['ข้าวโพด', 'vegetable', 'กิโลกรัม', 20, 5, 8],
  ['เห็ดเข็มทอง', 'vegetable', 'กิโลกรัม', 15, 4, 15],
  ['เห็ดออรินจิ', 'vegetable', 'kg', 6, 2, 90],
  ['ขึ้นฉ่าย', 'vegetable', 'กิโลกรัม', 12, 3, 8],
  ['ต้นหอม', 'vegetable', 'กิโลกรัม', 20, 5, 12],
  ['ผักชี', 'vegetable', 'กิโลกรัม', 15, 4, 15],
  ['น้ำจิ้มสุกี้', 'sauce', 'ลิตร', 20, 5, 65],
  ['น้ำจิ้มซีฟู้ด', 'sauce', 'ลิตร', 15, 4, 70],
  ['ซอสพริก', 'sauce', 'ลิตร', 12, 3, 45],
  ['ซอสมะเขือเทศ', 'sauce', 'ลิตร', 14, 4, 42],
  ['ซอสหอยนางรม', 'sauce', 'ลิตร', 10, 3, 55],
  ['ซีอิ๊วขาว', 'sauce', 'ลิตร', 12, 3, 38],
  ['น้ำปลา', 'sauce', 'ลิตร', 10, 3, 35],
  ['มายองเนส', 'sauce', 'ลิตร', 8, 2, 85],
  ['น้ำจิ้มแจ่ว', 'sauce', 'ลิตร', 30, 8, 12],
  ['น้ำจิ้มหมูกระทะ', 'sauce', 'ลิตร', 9, 3, 60]
]

function createInitialState() {
  const products = []
  branches.forEach((branch, branchIndex) => {
    sampleItems.forEach((item, index) => {
      const stock = Math.max(0, item[3] + (branchIndex * 2) - (index % 4 === 0 ? 2 : 0))
      products.push({
        id: `${branch.id}-${index + 1}`,
        code: `RM-${String(index + 1).padStart(3, '0')}`,
        name: item[0],
        category: item[1],
        unit: categoryUnit(item[1]),
        stock,
        minStock: item[4],
        cost: item[5],
        branchId: branch.id
      })
    })
  })
  return { products, logs: [], sales: [] }
}

function loadState() {
  try {
    const saved = localStorage.getItem(STORAGE_KEY)
    if (saved) {
      const parsed = JSON.parse(saved)
      const initial = createInitialState()
      return {
        products: Array.isArray(parsed.products) ? parsed.products.map(product => ({ ...product, unit: categoryUnit(product.category) })) : initial.products,
        logs: Array.isArray(parsed.logs) ? parsed.logs : [],
        sales: Array.isArray(parsed.sales) ? parsed.sales : []
      }
    }
  } catch (error) {
    console.warn('Unable to load demo data', error)
  }
  return createInitialState()
}

const db = reactive(loadState())

// LIVE DATE AND TIME
const currentDateTime = ref(new Date())

let clockInterval = null

onMounted(() => {
  clockInterval = window.setInterval(() => {
    currentDateTime.value = new Date()
  }, 1000)
})

onUnmounted(() => {
  if (clockInterval) {
    window.clearInterval(clockInterval)
  }
})

const currentDateText = computed(() => {
  return new Intl.DateTimeFormat('th-TH', {
    dateStyle: 'long'
  }).format(currentDateTime.value)
})

const currentTimeText = computed(() => {
  return new Intl.DateTimeFormat('th-TH', {
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit',
    hour12: false
  }).format(currentDateTime.value)
})

watch(db, value => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(value))
}, { deep: true })

const loginForm = reactive({ username: '', password: '', branchId: 'branch1' })
const isLoggedIn = ref(false)
const isBoss = ref(false)
const loginBranchId = ref('branch1')
const activePage = ref('dashboard')
const showLowStockOnDashboard = ref(false)
const branchFilter = ref('all')
const mobileMenuOpen = ref(false)
const searchText = ref('')
const categoryFilter = ref('all')
const historyType = ref('all')
const showSalesModal = ref(false)

// EDIT PRODUCT
const showEditModal = ref(false)

const editForm = reactive({
  productId: '',
  name: '',
  code: '',
  category: 'meat',
  unit: '',
  minStock: 0,
  stock: 0,
  image: ''
})


const quickWithdrawCounts = reactive({})
const receiveForm = reactive({ category: 'meat', productId: '', quantity: null, note: '' })
const salesForm = reactive({ branchId: 'branch1', amount: null, source: 'POS', note: '' })
const toast = reactive({ message: '', type: 'success' })

const isBossUsername = computed(() => ['boss', 'owner'].includes(loginForm.username.toLowerCase()))

const navItems = [
  { id: 'dashboard', label: 'Dashboard', icon: '▦' },
  { id: 'low-stock', label: 'แจ้งเตือนสต็อก', icon: '!' },
  { id: 'ingredients', label: 'รายการวัตถุดิบ', icon: '▤' },
  { id: 'receive', label: 'เพิ่มสต็อก', icon: '＋' },
  { id: 'meat', label: 'สต็อกเนื้อสัตว์', icon: '◈' },
  { id: 'vegetable', label: 'สต็อกผัก', icon: '❋' },
  { id: 'sauce', label: 'สต็อกซอส / น้ำจิ้ม', icon: '◉' },
  { id: 'history', label: 'ประวัติรายการ', icon: '◷' },
  { id: 'sales', label: 'รายงานยอดขาย', icon: '▥' }
]

const pageTitle = computed(() => activePage.value === 'low-stock' ? 'รายการแจ้งเตือนสต็อก' : (navItems.find(item => item.id === activePage.value)?.label || 'Dashboard'))
const userInitial = computed(() => loginForm.username.trim().charAt(0).toUpperCase() || 'U')
const currentBranch = computed(() => branches.find(branch => branch.id === loginBranchId.value))
const currentViewBranchName = computed(() => isBoss.value && branchFilter.value === 'all'
  ? 'ภาพรวมทุกสาขา'
  : branchName(isBoss.value ? branchFilter.value : loginBranchId.value))

const scopedProducts = computed(() => {
  if (isBoss.value) {
    return branchFilter.value === 'all'
      ? db.products
      : db.products.filter(item => item.branchId === branchFilter.value)
  }
  return db.products.filter(item => item.branchId === loginBranchId.value)
})

const filteredProducts = computed(() => scopedProducts.value.filter(item => {
  const matchesSearch = item.name.toLowerCase().includes(searchText.value.toLowerCase())
  const matchesCategory = categoryFilter.value === 'all' || item.category === categoryFilter.value
  return matchesSearch && matchesCategory
}))

const categoryProducts = computed(() => scopedProducts.value.filter(item =>
  item.category === activePage.value &&
  item.name.toLowerCase().includes(searchText.value.toLowerCase())
))

const lowStockItems = computed(() => scopedProducts.value.filter(item => Number(item.stock) <= Number(item.minStock)))
const chartBranches = computed(() => branches.map(branch => ({
  ...branch,
  count: (isBoss.value && branchFilter.value === 'all'
    ? db.products.filter(item => item.branchId === branch.id)
    : scopedProducts.value.filter(item => item.branchId === branch.id)).length
})))

const dashboardStats = computed(() => ({
  totalItems: scopedProducts.value.length,
  stockValue: scopedProducts.value.reduce((sum, item) => sum + item.stock * item.cost, 0),
  lowStock: lowStockItems.value.length
}))

const categorySummary = computed(() => {
  const defs = [
    { id: 'meat', label: 'เนื้อสัตว์', color: 'purple' },
    { id: 'vegetable', label: 'ผัก', color: 'green' },
    { id: 'sauce', label: 'ซอส / น้ำจิ้ม', color: 'orange' }
  ]
  const total = scopedProducts.value.length || 1
  return defs.map(def => {
    const count = scopedProducts.value.filter(item => item.category === def.id).length
    return { ...def, count, percent: Math.round(count / total * 100) }
  })
})

const receiveProducts = computed(() => scopedProducts.value.filter(item => item.category === receiveForm.category))
const selectedReceiveProduct = computed(() => db.products.find(item => item.id === receiveForm.productId))

const scopedLogs = computed(() => {
  if (isBoss.value) return branchFilter.value === 'all' ? db.logs : db.logs.filter(log => log.branchId === branchFilter.value)
  return db.logs.filter(log => log.branchId === loginBranchId.value)
})
const filteredLogs = computed(() => {
  const search = searchText.value.toLowerCase()
  const visibleLogs = scopedLogs.value.filter(log => {
    // ซ่อนประวัติการย้อนกลับรายการเบิก และข้อมูลย้อนกลับที่เคยบันทึกไว้ก่อนหน้านี้
    if ((log.note || '').includes('ย้อนกลับ')) return false
    const matchesSearch = log.productName.toLowerCase().includes(search) || log.username.toLowerCase().includes(search)
    const matchesType = historyType.value === 'all' || log.type === historyType.value
    return matchesSearch && matchesType
  })
  const grouped = new Map()
  visibleLogs.forEach(log => {
    const key = `${String(log.productName || '').trim().toLocaleLowerCase()}|${log.type}|${log.branchId}`
    const current = grouped.get(key)
    if (current) {
      current.quantity += Number(log.quantity) || 0
      current.unit = categoryUnit(current.category || log.category)
      current.entries += 1
      if (new Date(log.createdAt) > new Date(current.createdAt)) {
        current.createdAt = log.createdAt
        current.username = log.username
        current.note = log.note
      }
    } else {
      grouped.set(key, { ...log, key, unit: categoryUnit(log.category), quantity: Number(log.quantity) || 0, entries: 1 })
    }
  })
  return [...grouped.values()].sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt))
})

const scopedSales = computed(() => {
  if (isBoss.value) return branchFilter.value === 'all' ? db.sales : db.sales.filter(sale => sale.branchId === branchFilter.value)
  return db.sales.filter(sale => sale.branchId === loginBranchId.value)
})
const filteredSales = computed(() => scopedSales.value)
const totalSales = computed(() => filteredSales.value.reduce((sum, sale) => sum + Number(sale.amount), 0))
const averageSales = computed(() => filteredSales.value.length ? totalSales.value / filteredSales.value.length : 0)
const availableBranches = computed(() => isBoss.value
  ? branches
  : branches.filter(branch => branch.id === loginBranchId.value))

const todayText = computed(() => new Intl.DateTimeFormat('th-TH', {
  dateStyle: 'medium'
}).format(new Date()))

watch(branchFilter, () => {
  receiveForm.productId = ''
  searchText.value = ''
})

watch(() => receiveForm.category, () => {
  receiveForm.productId = ''
})

function login() {
  if (!loginForm.username || !loginForm.password) {
    notify('กรุณากรอกชื่อผู้ใช้และรหัสผ่าน', 'error')
    return
  }
  isBoss.value = ['boss', 'owner'].includes(loginForm.username.toLowerCase())
  if (!isBoss.value && !loginForm.branchId) {
    notify('กรุณาเลือกสาขาก่อนเข้าสู่ระบบ', 'error')
    return
  }
  loginBranchId.value = loginForm.branchId
  branchFilter.value = isBoss.value ? 'all' : loginForm.branchId
  isLoggedIn.value = true
  activePage.value = 'dashboard'
  notify('เข้าสู่ระบบสำเร็จ')
}

function logout() {
  isLoggedIn.value = false
  isBoss.value = false
  loginForm.password = ''
  activePage.value = 'dashboard'
  mobileMenuOpen.value = false
}

function goTo(page) {
  activePage.value = page
  searchText.value = ''
  mobileMenuOpen.value = false
}

function toggleLowStockOnDashboard() {
  showLowStockOnDashboard.value = !showLowStockOnDashboard.value
}

function branchName(id) {
  return branches.find(branch => branch.id === id)?.name || '-'
}

function productInitial(name) {
  return String(name || 'วัตถุดิบ').trim().charAt(0) || 'ว'
}

function categoryLabel(category) {
  return ({ meat: 'เนื้อสัตว์', vegetable: 'ผัก', sauce: 'ซอส / น้ำจิ้ม' })[category] || category
}

function quantity(value) {
  return Number(value || 0).toLocaleString('th-TH', { maximumFractionDigits: 3 })
}

function money(value) {
  return Number(value || 0).toLocaleString('th-TH', {
    style: 'currency',
    currency: 'THB',
    maximumFractionDigits: 2
  })
}

function stockStatus(item) {
  if (item.stock <= 0) return 'danger'
  if (item.stock <= item.minStock) return 'warning'
  return 'success'
}

function stockStatusLabel(item) {
  if (item.stock <= 0) return 'หมดสต็อก'
  if (item.stock <= item.minStock) return 'ใกล้หมด'
  return 'ปกติ'
}

function barHeight(value) {
  const max = Math.max(...chartBranches.value.map(item => item.count), 1)
  return `${Math.max(8, value / max * 100)}%`
}

function notify(message, type = 'success') {
  toast.message = message
  toast.type = type
  window.clearTimeout(notify.timer)
  notify.timer = window.setTimeout(() => {
    toast.message = ''
  }, 2800)
}

function addLog(type, product, amount, note) {
  db.logs.unshift({
    id: `LOG-${Date.now()}-${Math.random().toString(16).slice(2, 6)}`,
    type,
    productId: product.id,
    productName: product.name,
    category: product.category,
    branchId: product.branchId,
    quantity: amount,
    unit: product.unit,
    username: loginForm.username,
    note: note || '',
    createdAt: new Date().toISOString()
  })
}

function quickWithdraw(product) {
  if (!product) return
  if (Number(product.stock) < 1) return notify('สต็อกไม่เพียงพอสำหรับการเบิก 1 หน่วย', 'error')
  product.stock = Number((product.stock - 1).toFixed(3))
  quickWithdrawCounts[product.id] = (quickWithdrawCounts[product.id] || 0) + 1
  addLog('withdraw', product, 1, 'เบิกด่วนจากหน้ารายการวัตถุดิบ')
  notify(`เบิก ${product.name} แล้ว 1 ${product.unit}`)
}

function undoQuickWithdraw(product) {
  if (!product || !(quickWithdrawCounts[product.id] > 0)) return
  product.stock = Number((product.stock + 1).toFixed(3))
  quickWithdrawCounts[product.id] -= 1
  notify(`ย้อนกลับ ${product.name} 1 ${product.unit} แล้ว`)
}

function submitReceive() {
  const product = selectedReceiveProduct.value
  const amount = Number(receiveForm.quantity)
  if (!product) return notify('กรุณาเลือกวัตถุดิบ', 'error')
  if (!Number.isFinite(amount) || amount <= 0) return notify('กรุณาระบุจำนวนที่ถูกต้อง', 'error')

  product.stock = Number((product.stock + amount).toFixed(3))
  addLog('receive', product, amount, receiveForm.note)
  receiveForm.productId = ''
  receiveForm.quantity = null
  receiveForm.note = ''
  notify('เพิ่มสต็อกเรียบร้อย')
}

function openSalesModal() {
  salesForm.branchId = isBoss.value
    ? (branchFilter.value === 'all' ? 'branch1' : branchFilter.value)
    : loginBranchId.value
  showSalesModal.value = true
}

function submitSale() {
  const amount = Number(salesForm.amount)
  const branchId = isBoss.value ? salesForm.branchId : loginBranchId.value

  if (!branchId || !branches.some(branch => branch.id === branchId)) {
    notify('กรุณาเลือกสาขาที่ถูกต้อง', 'error')
    return
  }

  if (!Number.isFinite(amount) || amount <= 0) {
    notify('กรุณาระบุยอดขายที่ถูกต้อง', 'error')
    return
  }

  db.sales.unshift({
    id: `SALE-${Date.now()}-${Math.random().toString(16).slice(2, 6)}`,
    branchId,
    amount: Number(amount.toFixed(2)),
    source: salesForm.source || 'POS',
    username: loginForm.username,
    note: salesForm.note || '',
    createdAt: new Date().toISOString()
  })

  showSalesModal.value = false
  salesForm.branchId = isBoss.value ? (branchFilter.value === 'all' ? 'branch1' : branchFilter.value) : loginBranchId.value
  salesForm.amount = null
  salesForm.source = 'POS'
  salesForm.note = ''
  notify('บันทึกยอดขายเรียบร้อยแล้ว', 'success')
}

function dateTime(value) {
  if (!value) return '-'
  const date = new Date(value)
  if (Number.isNaN(date.getTime())) return '-'

  return new Intl.DateTimeFormat('th-TH', {
    dateStyle: 'medium',
    timeStyle: 'short',
    hour12: false
  }).format(date)
}

function openEditProduct(item) {
  if (!item) return

  editForm.productId = item.id
  editForm.name = item.name || ''
  editForm.code = item.code || ''
  editForm.category = item.category || 'meat'
  editForm.unit = categoryUnit(item.category)
  editForm.minStock = Number(item.minStock) || 0
  editForm.stock = Number(item.stock) || 0
  editForm.image = item.image || ''

  showEditModal.value = true
}

function saveProductEdit() {
  const product = db.products.find(
    item => item.id === editForm.productId
  )

  if (!product) {
    notify('ไม่พบข้อมูลวัตถุดิบ', 'error')
    return
  }

  if (!editForm.name.trim()) {
    notify('กรุณากรอกชื่อวัตถุดิบ', 'error')
    return
  }

  const minStock = Number(editForm.minStock)

  if (!Number.isFinite(minStock) || minStock < 0) {
    notify('จุดแจ้งเตือนต้องเป็นตัวเลขตั้งแต่ 0 ขึ้นไป', 'error')
    return
  }

  product.name = editForm.name.trim()
  product.code = editForm.code.trim()
  product.category = editForm.category
  product.unit = categoryUnit(editForm.category)
  product.minStock = minStock
  product.image = editForm.image

  showEditModal.value = false

  notify('บันทึกข้อมูลวัตถุดิบเรียบร้อยแล้ว', 'success')
}

function onImageSelected(event) {
  const file = event.target.files?.[0]
  if (!file) return

  if (!file.type.startsWith('image/')) {
    notify('กรุณาเลือกไฟล์รูปภาพเท่านั้น', 'error')
    event.target.value = ''
    return
  }

  if (file.size > 8 * 1024 * 1024) {
    notify('รูปภาพต้องมีขนาดไม่เกิน 8 MB', 'error')
    event.target.value = ''
    return
  }

  const reader = new FileReader()

  reader.onload = () => {
    editForm.image = reader.result
  }

  reader.onerror = () => {
    notify('ไม่สามารถอ่านไฟล์รูปภาพได้', 'error')
  }

  reader.readAsDataURL(file)
}



</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Thai:wght@300;400;500;600;700&display=swap');

:root {
  font-family: 'IBM Plex Sans Thai', sans-serif;
  color: #252b36;
  background: #f5f7fa;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
}
* { box-sizing: border-box; }
body { margin: 0; min-width: 320px; }
button, input, select, textarea { font: inherit; }
button { cursor: pointer; }
.app-shell { min-height: 100vh; background: #f5f7fa; }
.muted, .muted-text { color: #8992a2; }
.eyebrow { color: #8b93a3; font-size: 10px; letter-spacing: 1.5px; font-weight: 700; margin: 0 0 5px; }
.brand-mark { width: 54px; height: 54px; display: grid; place-items: center; border-radius: 17px; background: #243c32; color: #fff; font-size: 19px; font-weight: 700; letter-spacing: 1px; margin: 0 auto 20px; }
.small-mark { width: 39px; height: 39px; border-radius: 12px; margin: 0; font-size: 14px; flex: 0 0 auto; }

/* Login */
.login-screen { min-height: 100vh; display: grid; place-items: center; padding: 28px 16px; background: radial-gradient(circle at 15% 15%, #e7efe9, transparent 35%), #f4f6f5; }
.login-card { width: min(100%, 480px); background: #fff; border: 1px solid #e9ece9; border-radius: 24px; padding: 42px; box-shadow: 0 20px 70px #263d3210; }
.login-card h1 { text-align: center; font-size: 25px; margin: 0 0 5px; }
.login-card > .muted { text-align: center; margin: 0 0 30px; font-size: 13px; }
.login-form { display: flex; flex-direction: column; gap: 10px; }
.login-form label, .field label { color: #535e6d; font-size: 12px; font-weight: 600; }
.login-form input, .field input, .field select, .field textarea, .toolbar input, .toolbar select { width: 100%; border: 1px solid #e2e7e5; border-radius: 10px; background: #fff; padding: 11px 13px; color: #29332f; outline: none; transition: .2s; }
.login-form input:focus, .field input:focus, .field select:focus, .field textarea:focus, .toolbar input:focus, .toolbar select:focus { border-color: #789b87; box-shadow: 0 0 0 3px #789b8718; }
.branch-picker { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin: 2px 0 8px; }
.branch-option { min-width: 0; display: flex; flex-direction: column; align-items: center; gap: 5px; padding: 13px 5px; border: 1px solid #e5eae7; border-radius: 12px; background: #fff; color: #4c5a51; }
.branch-option strong { font-size: 12px; }
.branch-option small { font-size: 9px; color: #9ba49e; }
.branch-option.selected { border-color: #527c63; background: #f1f6f2; color: #315b40; }
.branch-dot { width: 8px; height: 8px; border-radius: 50%; background: #cbd5ce; }
.branch-option.selected .branch-dot { background: #528264; }
.btn { border: 0; border-radius: 10px; padding: 11px 17px; font-size: 13px; font-weight: 600; transition: .2s; }
.btn-primary { color: #fff; background: #294b39; }
.btn-primary:hover { background: #1d392a; transform: translateY(-1px); }
.login-submit { width: 100%; margin-top: 8px; padding: 13px; }
.login-note { background: #f5f7f5; border-radius: 12px; padding: 13px 15px; margin-top: 22px; }
.login-note strong { font-size: 11px; color: #53695b; }
.login-note p { font-size: 11px; color: #87918a; margin: 4px 0 0; line-height: 1.6; }

/* Layout */
.workspace { display: flex; min-height: 100vh; }
.sidebar { width: 250px; background: #fff; border-right: 1px solid #e9eceb; padding: 24px 16px 18px; display: flex; flex-direction: column; flex: 0 0 250px; }
.sidebar-brand { display: flex; align-items: center; gap: 11px; padding: 0 8px 25px; }
.sidebar-brand strong { display: block; font-size: 12px; letter-spacing: .7px; color: #34483b; }
.sidebar-brand small { display: block; font-size: 8px; letter-spacing: 1px; color: #a2aaa4; margin-top: 3px; }
.profile-box { display: flex; align-items: center; gap: 10px; background: #f6f8f6; padding: 12px; border-radius: 13px; margin-bottom: 27px; }
.avatar, .top-avatar { width: 34px; height: 34px; border-radius: 11px; background: #dce9df; color: #315c40; display: grid; place-items: center; font-weight: 700; font-size: 13px; }
.profile-info { min-width: 0; flex: 1; }
.profile-info strong { display: block; font-size: 12px; overflow: hidden; text-overflow: ellipsis; }
.profile-info small { display: block; font-size: 10px; color: #89958d; margin-top: 2px; }
.status-dot { width: 7px; height: 7px; border-radius: 50%; background: #55ad77; flex: 0 0 auto; }
.nav-heading { font-size: 9px; letter-spacing: 1.2px; color: #a1aaa4; font-weight: 700; padding: 0 12px; margin: 0 0 9px; }
.main-nav { display: flex; flex-direction: column; gap: 4px; }
.nav-item { width: 100%; display: flex; align-items: center; gap: 12px; border: 0; border-radius: 9px; background: transparent; color: #68736d; text-align: left; padding: 11px 12px; font-size: 12px; transition: .18s; }
.nav-item:hover { background: #f5f7f5; color: #355d43; }
.nav-item.active { color: #315c40; background: #edf4ef; font-weight: 600; }
.nav-icon { width: 18px; font-size: 17px; text-align: center; }
.sidebar-bottom { margin-top: auto; }
.system-status { display: flex; gap: 9px; align-items: center; padding: 12px 10px; background: #f6f8f6; border-radius: 10px; }
.system-status strong { display: block; font-size: 10px; }
.system-status small { display: block; color: #9aa39c; font-size: 9px; margin-top: 2px; }
.logout-btn { width: 100%; background: transparent; border: 0; color: #9a6868; text-align: left; padding: 15px 10px 5px; font-size: 12px; }
.main-area { min-width: 0; flex: 1; }
.topbar { min-height: 82px; background: #fff; border-bottom: 1px solid #e9eceb; display: flex; align-items: center; justify-content: space-between; padding: 15px 32px; gap: 20px; }
.topbar-left, .topbar-right { display: flex; align-items: center; gap: 15px; }
.topbar h2 { font-size: 19px; margin: 0; font-weight: 600; color: #303a34; }
.topbar-right { gap: 12px; }
.branch-label { font-size: 11px; color: #89938d; }
.branch-filter { border: 1px solid #e4e9e5; background: #fff; padding: 8px 30px 8px 10px; border-radius: 9px; color: #47534b; font-size: 11px; }
.today-date { font-size: 11px; color: #8a948e; padding-left: 12px; border-left: 1px solid #e7ebe8; }
.top-avatar { border-radius: 50%; width: 32px; height: 32px;  }
.mobile-menu-btn { display: none; border: 0; background: #f1f4f1; border-radius: 8px; padding: 7px 10px; }
.content-area { padding: 28px 32px 45px; max-width: 1800px; margin: 0 auto; }
.welcome-row, .page-intro { display: flex; align-items: center; justify-content: space-between; gap: 16px; margin-bottom: 20px; }
.welcome-row h3, .page-intro h3 { margin: 0 0 4px; font-size: 18px; font-weight: 600; }
.welcome-row p, .page-intro p { margin: 0; color: #929b95; font-size: 11px; }
.data-tag, .count-chip { background: #edf4ef; color: #477154; border-radius: 20px; padding: 7px 12px; font-size: 10px; font-weight: 600; white-space: nowrap; }

/* Dashboard */
.stats-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 14px; margin-bottom: 17px; }
.stat-card, .panel, .stock-item-card { background: #fff; border: 1px solid #e9edeb; border-radius: 14px; box-shadow: 0 3px 14px #1e302508; }
.stat-card { padding: 17px 18px; }
.stat-top { display: flex; justify-content: space-between; align-items: center; color: #89938c; font-size: 10px; margin-bottom: 13px; }
.stat-card > strong { display: block; color: #303b34; font-size: 25px; font-weight: 600; letter-spacing: -.5px; }
.stat-card > small { display: block; font-size: 9px; color: #a0a8a2; margin-top: 4px; }
.stat-icon { width: 31px; height: 31px; display: grid; place-items: center; border-radius: 10px; font-size: 15px; }
.stat-icon.purple { background: #f0edfa; color: #8975bd; }
.stat-icon.blue { background: #edf3fb; color: #6d8fbd; }
.stat-icon.orange { background: #fff4e8; color: #d69a54; }
.stat-icon.red { background: #fceeee; color: #c87878; }
.dashboard-grid { display: grid; grid-template-columns: 1.4fr 1fr; gap: 15px; margin-bottom: 17px; }
.panel { padding: 19px; margin-bottom: 16px; min-width: 0; }
.panel-heading { display: flex; justify-content: space-between; align-items: center; gap: 12px; margin-bottom: 18px; }
.panel-heading h3, .action-form h3, .side-info h3 { font-size: 13px; margin: 0 0 4px; font-weight: 600; }
.panel-heading p { color: #9aa29c; font-size: 10px; margin: 0; }
.panel-icon { color: #789582; font-size: 19px; }
.bar-chart { height: 190px; display: flex; justify-content: space-around; align-items: flex-end; padding: 10px 20px 0; border-bottom: 1px solid #edf0ee; }
.bar-group { display: flex; height: 100%; flex-direction: column; justify-content: flex-end; align-items: center; gap: 7px; min-width: 35px; }
.bar-value { color: #77847a; font-size: 10px; }
.bar-track { width: 37px; height: 130px; background: #f1f4f1; border-radius: 7px 7px 2px 2px; display: flex; align-items: flex-end; overflow: hidden; }
.bar-fill { width: 100%; min-height: 4px; background: linear-gradient(180deg, #8eae98, #426c51); border-radius: 6px 6px 0 0; }
.bar-group small { font-size: 9px; color: #8c978f; }
.category-progress { margin: 17px 0; }
.progress-label { display: flex; justify-content: space-between; color: #667269; font-size: 10px; margin-bottom: 7px; }
.progress-label strong { color: #89958d; font-weight: 500; }
.progress-track { height: 7px; border-radius: 20px; background: #f0f2f0; overflow: hidden; }
.progress-fill { height: 100%; border-radius: 20px; }
.progress-fill.purple { background: #a99acb; }
.progress-fill.green { background: #7fa88b; }
.progress-fill.orange { background: #d9ae79; }
.text-btn { background: none; border: 0; color: #5a8067; font-size: 10px; }

/* Tables */
.toolbar { display: flex; align-items: center; gap: 10px; margin-bottom: 14px; }
.search-input { max-width: 330px; }
.filter-select { max-width: 200px; }
.table-panel { padding: 0; overflow: hidden; }
.table-wrap { width: 100%; overflow-x: auto; }
table { width: 100%; border-collapse: collapse; min-width: 760px; font-size: 11px; }
th, td { padding: 12px 13px; text-align: left; border-bottom: 1px solid #edf0ee; border-right: 1px solid #edf0ee; white-space: nowrap; }
th:last-child, td:last-child { border-right: 0; }
th { background: #f8faf8; color: #7c8980; font-size: 10px; font-weight: 600; }
td { color: #59645d; }
tbody tr:hover { background: #fbfcfb; }
.product-cell { display: flex; align-items: center; gap: 9px; }
.product-cell strong { color: #46534a; font-size: 11px; font-weight: 500; }
.product-thumb { width: 31px; height: 31px; border-radius: 9px; display: grid; place-items: center; background: #f0f4f0; color: #62816a; font-size: 12px; font-weight: 600; flex: 0 0 auto; }
.number-cell { font-variant-numeric: tabular-nums; color: #435b49; }
.status-pill { display: inline-block; border-radius: 20px; padding: 4px 8px; font-size: 9px; font-weight: 600; }
.status-pill.success { background: #edf6ef; color: #548260; }
.status-pill.warning { background: #fff5e9; color: #c28a46; }
.status-pill.danger { background: #fceeee; color: #c36f6f; }
.status-pill.info { background: #edf3fa; color: #6686b0; }
.empty-cell { text-align: center; color: #a1aaa4; padding: 30px; }
.positive-number { color: #4d9661; font-weight: 600; }
.negative-number { color: #bd7777; font-weight: 600; }

/* Forms */
.form-layout { display: grid; grid-template-columns: minmax(0, 1.5fr) minmax(240px, .8fr); gap: 16px; align-items: start; }
.action-form { padding: 23px; }
.action-form > h3 { margin-bottom: 20px; }
.form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; }
.field { display: flex; flex-direction: column; gap: 7px; margin-bottom: 15px; min-width: 0; }
.field input:disabled { background: #f6f8f6; color: #8d9890; }
.field textarea { resize: vertical; }
.full-field { grid-column: 1 / -1; }
.stock-info { display: flex; align-items: center; justify-content: space-between; padding: 13px 15px; border-radius: 10px; background: #f2f6f2; margin: 4px 0 17px; font-size: 11px; color: #748078; }
.stock-info strong { color: #365f43; font-size: 14px; }
.form-submit { width: 100%; padding: 13px; }
.side-info { padding: 23px; }
.info-symbol { width: 38px; height: 38px; border-radius: 12px; display: grid; place-items: center; background: #edf3fb; color: #698cb8; font-size: 20px; margin-bottom: 15px; }
.receive-symbol { background: #edf6ef; color: #5e946d; }
.side-info ul { padding-left: 17px; margin: 14px 0 0; color: #87928a; font-size: 11px; line-height: 1.9; }

/* Category stock cards */
.stock-card-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 13px; }
.stock-item-card { padding: 16px; }
.stock-card-top { display: flex; align-items: center; justify-content: space-between; gap: 8px; }
.large-thumb { width: 42px; height: 42px; font-size: 16px; }
.stock-item-card h4 { font-size: 13px; margin: 13px 0 3px; color: #455248; }
.stock-item-card > p { color: #9ba49d; font-size: 10px; margin: 0; }
.stock-amount { margin: 17px 0 12px; display: flex; align-items: baseline; gap: 7px; }
.stock-amount strong { font-size: 27px; color: #345b40; font-weight: 600; }
.stock-amount span { color: #8d9990; font-size: 11px; }
.stock-card-bottom { border-top: 1px solid #edf0ee; padding-top: 10px; display: flex; justify-content: space-between; color: #9aa39c; font-size: 9px; }
.stock-card-bottom strong { color: #758178; font-weight: 500; }
.stock-card-actions {
  display: flex;
  justify-content: flex-end;
  padding-top: 12px;
}
.field-hint {
  display: block;
  margin-top: 5px;
  color: #929c95;
  font-size: 10px;
  line-height: 1.5;
}
.selected-product-preview {
  display: flex;
  align-items: center;
  gap: 14px;
  width: 100%;
  padding: 12px;
  border: 1px solid #e8eee9;
  border-radius: 12px;
  background: #f9fbf9;
}
.selected-product-image {
  width: 76px;
  height: 76px;
  flex: 0 0 76px;
  display: grid;
  place-items: center;
  overflow: hidden;
  border-radius: 10px;
  background: #edf3ee;
  color: #62816a;
  font-size: 25px;
  font-weight: 600;
}
.selected-product-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.selected-product-details {
  display: flex;
  flex-direction: column;
  gap: 5px;
  min-width: 0;
}
.selected-product-details strong { color: #405448; font-size: 13px; }
.selected-product-details span, .selected-product-details small { color: #89958c; font-size: 10px; }

.empty-card { padding: 35px; text-align: center; color: #9aa49d; background: #fff; border-radius: 12px; grid-column: 1 / -1; }

/* Sales and modal */
.sales-stats { grid-template-columns: repeat(3, minmax(0, 1fr)); }
.report-note { font-size: 10px; color: #929c95; margin-top: 12px; }
.modal-backdrop { position: fixed; inset: 0; background: #1c2a2280; display: grid; place-items: center; padding: 18px; z-index: 50; }
.modal-card { width: min(100%, 450px); background: #fff; border-radius: 17px; padding: 23px; box-shadow: 0 20px 70px #0002; }
.modal-heading { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 20px; }
.modal-heading h3 { margin: 0 0 4px; font-size: 16px; }
.modal-heading p { margin: 0; color: #9aa39c; font-size: 10px; }
.close-btn { border: 0; background: #f1f4f1; width: 29px; height: 29px; border-radius: 8px; font-size: 20px; color: #718077; }
.toast-message { position: fixed; right: 22px; bottom: 22px; z-index: 100; padding: 13px 18px; border-radius: 11px; color: #fff; font-size: 12px; box-shadow: 0 8px 25px #0002; }
.toast-message.success { background: #315f43; }
.toast-message.error { background: #a84d4d; }
.toast-enter-active, .toast-leave-active { transition: .2s ease; }
.toast-enter-from, .toast-leave-to { opacity: 0; transform: translateY(8px); }

/* Responsive */
@media (min-width: 1600px) {
  .content-area { padding-left: 42px; padding-right: 42px; }
  .stats-grid { gap: 18px; }
  .stat-card { padding: 21px 23px; }
}
@media (max-width: 1100px) {
  .sidebar { width: 220px; flex-basis: 220px; }
  .content-area { padding: 23px 20px 35px; }
  .topbar { padding: 14px 20px; }
  .stats-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .stock-card-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
}
@media (max-width: 760px) {
  .sidebar { position: fixed; z-index: 40; top: 0; bottom: 0; left: 0; transform: translateX(-100%); transition: transform .22s ease; box-shadow: 10px 0 30px #00000010; }
  .sidebar.sidebar-open { transform: translateX(0); }
  .mobile-menu-btn { display: block; }
  .topbar { min-height: 70px; padding: 11px 14px; }
  .topbar h2 { font-size: 16px; }
  .topbar-right { gap: 7px; }
  .branch-label, .today-date { display: none; }
  .branch-filter { max-width: 125px; font-size: 10px; }
  .content-area { padding: 19px 13px 30px; }
  .dashboard-grid, .form-layout { grid-template-columns: 1fr; }
  .stock-card-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .panel { padding: 15px; }
  .table-panel { padding: 0; }
}
@media (max-width: 480px) {
  .login-card { padding: 28px 20px; }
  .login-card h1 { font-size: 21px; }
  .branch-picker { gap: 5px; }
  .branch-option { padding: 11px 3px; }
  .branch-option strong { font-size: 10px; }
  .stats-grid { gap: 9px; }
  .stat-card { padding: 13px; }
  .stat-card > strong { font-size: 21px; }
  .stat-top { font-size: 9px; }
  .stock-card-grid { gap: 9px; }
  .stock-item-card { padding: 12px; }
  .stock-item-card h4 { font-size: 11px; }
  .stock-amount strong { font-size: 23px; }
  .form-grid { grid-template-columns: 1fr; gap: 0; }
  .full-field { grid-column: auto; }
  .page-intro { align-items: flex-start; }
  .page-intro h3, .welcome-row h3 { font-size: 16px; }
  .top-avatar { display: none; }
}

/* Product editing */
.product-edit-trigger {
  display: flex;
  align-items: center;
  gap: 10px;
  border: 0;
  background: transparent;
  padding: 0;
  text-align: left;
  color: inherit;
  min-width: 180px;
}

.product-edit-trigger strong {
  font-size: 11px;
  font-weight: 500;
  color: #46534a;
}

.product-edit-trigger:hover strong {
  color: #315f43;
}

.product-edit-trigger .product-thumb {
  width: 45px;
  height: 45px;
  overflow: hidden;
  flex-shrink: 0;
  border: 1px solid #e8eee9;
  background: #f3f6f3;
}

.product-thumb img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.edit-hint {
  color: #789782;
  font-size: 9px;
  opacity: 0;
  transition: .2s;
}

.product-edit-trigger:hover .edit-hint {
  opacity: 1;
}

.edit-product-modal {
  max-height: 90vh;
  overflow-y: auto;
}

.image-upload-area {
  display: flex;
  align-items: center;
  gap: 17px;
  padding: 15px;
  background: #f7f9f7;
  border: 1px solid #e9eee9;
  border-radius: 13px;
  margin-bottom: 20px;
}

.image-preview {
  width: 90px;
  height: 90px;
  border-radius: 13px;
  background: #e9f0ea;
  border: 1px solid #dce7de;
  display: grid;
  place-items: center;
  overflow: hidden;
  color: #5e8267;
  font-size: 25px;
  font-weight: 600;
  flex-shrink: 0;
}

.image-preview img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.image-upload-info {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 5px;
}

.image-upload-info strong {
  font-size: 12px;
}

.image-upload-info small {
  font-size: 10px;
  color: #929d95;
}

.upload-image-btn {
  display: inline-flex;
  padding: 7px 12px;
  border-radius: 8px;
  background: #294b39;
  color: white !important;
  font-size: 10px !important;
  cursor: pointer;
  margin-top: 5px;
}

.upload-image-btn input {
  display: none;
}

.remove-image-btn {
  border: 0;
  background: transparent;
  color: #b56d6d;
  font-size: 10px;
  padding: 3px 0;
}

.locked-stock-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  padding: 13px 15px;
  border-radius: 10px;
  background: #f1f5f2;
  margin: 5px 0 18px;
}

.locked-stock-info strong,
.locked-stock-info small {
  display: block;
}

.locked-stock-info strong {
  font-size: 11px;
  color: #52665a;
}

.locked-stock-info small {
  font-size: 9px;
  color: #9aa49c;
  margin-top: 3px;
}

.locked-stock-info > span {
  color: #315d40;
  font-size: 15px;
  font-weight: 700;
  white-space: nowrap;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 9px;
}

.btn-cancel {
  background: #f0f2f0;
  color: #6c776f;
}

@media (max-width: 480px) {
  .edit-product-modal {
    padding: 17px;
  }

  .image-upload-area { flex-direction: column; align-items: stretch; }
  .image-preview { width: 100%; height: clamp(190px, 58vw, 280px); border-radius: 14px; }
  .image-upload-info { width: 100%; }
  .upload-image-btn { justify-content: center; width: 100%; padding: 11px 14px; }

  .product-edit-trigger {
    min-width: 155px;
  }

  .edit-hint {
    opacity: 1;
  }
}

/* PRODUCT TABLE */
.stock-table {
  min-width: 780px;
}

.stock-table th,
.stock-table td {
  vertical-align: middle;
}

.image-column {
  width: 90px;
  text-align: center;
}

.name-column {
  min-width: 170px;
}

.name-column strong {
  color: #46534a;
  font-size: 11px;
  font-weight: 600;
}

.table-product-image {
  width: 52px;
  height: 52px;
  margin: auto;
  display: grid;
  place-items: center;
  overflow: hidden;
  border-radius: 10px;
  background: #f0f4f0;
  color: #62816a;
  font-size: 17px;
  font-weight: 600;
  border: 1px solid #e8eee9;
}

.table-product-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.table-edit-btn {
  border: 1px solid #dce8df;
  border-radius: 8px;
  background: #f1f6f2;
  color: #315f43;
  padding: 7px 11px;
  font-size: 10px;
  font-weight: 600;
  white-space: nowrap;
}

.table-edit-btn:hover {
  background: #294b39;
  color: white;
}

@media (max-width: 760px) {
  .stock-table {
    min-width: 700px;
  }

  .table-product-image {
    width: 42px;
    height: 42px;
  }
}

/* LOGIN DATE AND TIME */
.login-datetime {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3px;
  margin: -15px 0 24px;
}

.login-datetime span {
  color: #929b95;
  font-size: 11px;
}

.login-datetime strong {
  color: #315c40;
  font-size: 19px;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
}

/* LIVE DATE AND TIME IN TOPBAR */
.live-datetime {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 2px;
  padding-left: 12px;
  border-left: 1px solid #e7ebe8;
  white-space: nowrap;
}

.live-date {
  font-size: 10px;
  color: #89938d;
}

.live-time {
  font-size: 14px;
  color: #315c40;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
}

@media (max-width: 760px) {
  .live-datetime {
    display: flex;
    padding-left: 8px;
  }

  .live-date {
    font-size: 8px;
  }

  .live-time {
    font-size: 12px;
  }
}



/* =========================================================
   BLUE PREMIUM THEME — FOOD STOCK MANAGEMENT
   ปรับโทนสีหลักเป็นฟ้า-น้ำเงิน ดูสะอาด ทันสมัย และสบายตา
   ========================================================= */
:root {
  color: #1e293b;
  background: #f3f8fd;
  --brand-950: #102a43;
  --brand-900: #163b63;
  --brand-800: #1d4e7a;
  --brand-700: #2563a6;
  --brand-600: #3182ce;
  --brand-500: #4299e1;
  --brand-100: #e4f1fc;
  --brand-50: #f1f8fe;
  --line-blue: #e1ebf5;
}
body { color: #243449; background: #f3f8fd; }
.app-shell { background: #f3f8fd; }

/* Login screen */
.login-screen {
  background:
    radial-gradient(circle at 12% 12%, #d9edff 0, transparent 34%),
    radial-gradient(circle at 88% 82%, #e5f3ff 0, transparent 32%),
    linear-gradient(135deg, #f7fbff, #edf5fc);
}
.login-card {
  border-color: #e1edf8;
  box-shadow: 0 24px 75px #1d4e7a14;
}
.brand-mark {
  background: linear-gradient(145deg, #398bd0, #174b7d);
  box-shadow: 0 9px 22px #2466a52b;
}
.login-card h1 { color: #183b5b; }
.eyebrow { color: #6e91b2; }
.login-form label, .field label { color: #425b74; }
.login-form input, .field input, .field select, .field textarea,
.toolbar input, .toolbar select {
  border-color: #dce8f3;
  color: #263f58;
  background: #fff;
}
.login-form input:focus, .field input:focus, .field select:focus,
.field textarea:focus, .toolbar input:focus, .toolbar select:focus {
  border-color: #62a5df;
  box-shadow: 0 0 0 3px #4299e11c;
}
.branch-option { border-color: #dce8f3; color: #49647e; }
.branch-option:hover { border-color: #8bbce6; background: #f6fbff; }
.branch-option.selected {
  border-color: #4b98d5;
  background: #eaf5ff;
  color: #1e5c91;
  box-shadow: inset 0 0 0 1px #4b98d51c;
}
.branch-dot { background: #c5d8e9; }
.branch-option.selected .branch-dot { background: #3182ce; }
.btn-primary {
  background: linear-gradient(135deg, #398bd0, #1e5d96);
  box-shadow: 0 7px 16px #286da52b;
}
.btn-primary:hover {
  background: linear-gradient(135deg, #2879bd, #174b7d);
}
.login-note { background: #f0f7fd; }
.login-note strong { color: #386b98; }
.login-note p { color: #7d94aa; }

/* Main layout and navigation */
.sidebar {
  background: #fff;
  border-right-color: #e1ebf5;
  box-shadow: 4px 0 18px #244b6a06;
}
.sidebar-brand strong { color: #1b456b; }
.sidebar-brand small { color: #8ba5bd; }
.profile-box, .system-status { background: #f1f7fc; }
.avatar, .top-avatar {
  background: #dceeff;
  color: #21649b;
}
.nav-heading { color: #91a8bd; }
.nav-item { color: #61778c; }
.nav-item:hover { background: #f0f7fd; color: #21649b; }
.nav-item.active {
  color: #1e639b;
  background: linear-gradient(90deg, #e5f2fd, #f1f8fe);
  box-shadow: inset 3px 0 0 #4299e1;
}
.status-dot { background: #43a879; }
.logout-btn { color: #9a7180; }
.topbar {
  background: #ffffffed;
  border-bottom-color: #e1ebf5;
  box-shadow: 0 3px 15px #1d4e7a05;
}
.topbar h2 { color: #1c3f60; }
.branch-label { color: #7c94aa; }
.branch-filter { border-color: #dce8f3; color: #34536f; }
.mobile-menu-btn { background: #eaf4fc; color: #286da5; }
.content-area { background: #f3f8fd; }
.welcome-row h3, .page-intro h3 { color: #1d4568; }
.welcome-row p, .page-intro p { color: #8198ad; }
.data-tag, .count-chip {
  background: #e5f2fd;
  color: #286da5;
}

/* Dashboard cards and charts */
.stat-card, .panel, .stock-item-card {
  border-color: #e2ebf4;
  box-shadow: 0 4px 18px #1e4e7409;
}
.stat-card > strong { color: #1c456a; }
.stat-top { color: #7890a6; }
.stat-icon.purple { background: #edf2ff; color: #7489c7; }
.stat-icon.blue { background: #e7f3ff; color: #3486c8; }
.bar-chart { border-bottom-color: #e6eef6; }
.bar-track { background: #edf4fa; }
.bar-fill { background: linear-gradient(180deg, #7bc0f1, #2675b7); }
.bar-value { color: #52718c; }
.bar-group small { color: #7e96aa; }
.progress-track { background: #edf3f8; }
.progress-fill.purple { background: #9a9ee0; }
.progress-fill.green { background: #65a9d8; }
.progress-fill.orange { background: #e0b06d; }
.text-btn { color: #2879b8; }
.panel-icon { color: #4c91c8; }

/* Tables */
th, td { border-bottom-color: #eaf0f6; border-right-color: #eaf0f6; }
th { background: #f1f7fc; color: #66839d; }
td { color: #52677b; }
tbody tr:hover { background: #f6faff; }
.product-cell strong, .name-column strong { color: #34536f; }
.product-thumb, .table-product-image {
  background: #eaf4fc;
  color: #347fb8;
  border-color: #dceaf6;
}
.number-cell { color: #286da5; }
.status-pill.info { background: #e8f3fd; color: #347db5; }
.empty-cell { color: #8ca1b4; }

/* Receive / withdraw forms and selected item preview */
.action-form, .side-info { border-color: #e0eaf4; }
.stock-info {
  background: #edf6fd;
  color: #66839c;
}
.stock-info strong { color: #236da8; }
.info-symbol {
  background: #e5f2fd;
  color: #347fba;
}
.receive-symbol { background: #e8f3fd; color: #347fba; }
.side-info ul { color: #7c93a8; }
.selected-product-preview {
  border-color: #dceaf6;
  background: #f5faff;
}
.selected-product-image {
  background: #e5f2fd;
  color: #347fba;
}
.selected-product-details strong { color: #285578; }
.selected-product-details span, .selected-product-details small { color: #7891a7; }
.field-hint { color: #8198ad; }

/* Stock category cards */
.stock-item-card h4 { color: #315675; }
.stock-item-card > p { color: #8299ad; }
.stock-amount strong { color: #21699f; }
.stock-amount span { color: #7891a7; }
.stock-card-bottom { border-top-color: #e8eff6; color: #8298aa; }
.stock-card-bottom strong { color: #5d7890; }
.table-edit-btn {
  border-color: #d4e6f5;
  background: #edf6fd;
  color: #286da5;
}
.table-edit-btn:hover { background: #286fa9; color: #fff; }

/* Modal, toast and live time */
.modal-backdrop { background: #102a4380; }
.modal-card { border: 1px solid #e1ebf5; }
.close-btn { background: #edf5fb; color: #55748e; }
.toast-message.success { background: #286fa9; }
.login-datetime strong, .live-time { color: #236da8; }
.live-datetime { border-left-color: #e1ebf5; }
.live-date { color: #8198ad; }

/* Small interaction details */
button, .branch-option, .nav-item, .table-edit-btn { -webkit-tap-highlight-color: transparent; }
button:focus-visible, select:focus-visible, input:focus-visible {
  outline: 3px solid #4299e14a;
  outline-offset: 2px;
}
@media (max-width: 760px) {
  .sidebar { box-shadow: 12px 0 35px #173c5a20; }
  .topbar { background: #fffffffa; }
}



/* Premium dashboard alert + low-stock view */
.low-stock-alert-banner {
  width: 100%; display: flex; align-items: center; gap: 15px; margin: 0 0 22px;
  padding: 17px 20px; text-align: left; border: 1px solid #f2caca; border-left: 5px solid #dc4545;
  border-radius: 15px; background: linear-gradient(105deg, #fff5f5 0%, #fff 72%);
  color: #8f3030; box-shadow: 0 7px 22px rgba(170, 48, 48, .07); transition: .2s ease;
}
.low-stock-alert-banner:hover { transform: translateY(-2px); border-color: #e9a6a6; box-shadow: 0 10px 26px rgba(170, 48, 48, .12); }
.alert-banner-icon { width: 39px; height: 39px; flex: 0 0 39px; display: grid; place-items: center; border-radius: 12px; background: #ffe2e2; color: #c83232; font-size: 21px; font-weight: 800; }
.alert-banner-copy { display: grid; gap: 3px; flex: 1; min-width: 0; }
.alert-banner-copy strong { color: #9b3030; font-size: 13px; }
.alert-banner-copy small { color: #a66c6c; font-size: 11px; }
.alert-banner-count { color: #bd3333; font-size: 23px; font-weight: 700; white-space: nowrap; }
.alert-banner-count small { font-size: 10px; font-weight: 500; }
.alert-banner-arrow { color: #b43c3c; font-size: 11px; font-weight: 700; white-space: nowrap; }
.low-stock-alert-banner.is-clear { border-color: #cce9da; border-left-color: #36a477; background: linear-gradient(105deg, #f0fbf5, #fff 72%); color: #26734f; }
.low-stock-alert-banner.is-clear .alert-banner-icon { background: #dff5e9; color: #25865c; }
.low-stock-alert-banner.is-clear .alert-banner-copy strong, .low-stock-alert-banner.is-clear .alert-banner-count, .low-stock-alert-banner.is-clear .alert-banner-arrow { color: #26734f; }
.low-stock-alert-banner.is-clear .alert-banner-copy small { color: #729b86; }
.low-stock-page-intro { align-items: center; }
.low-stock-total { padding: 8px 14px; border: 1px solid #f2caca; border-radius: 999px; background: #fff1f1; color: #b93636; font-size: 12px; font-weight: 700; white-space: nowrap; }
.low-stock-help { display: flex; align-items: flex-start; gap: 12px; margin-bottom: 17px; padding: 15px 17px; background: #f5faff; border-color: #dceaf6; }
.low-stock-help-icon { width: 23px; height: 23px; flex: 0 0 23px; display: grid; place-items: center; border-radius: 50%; background: #e0effc; color: #347fb8; font-size: 12px; font-weight: 700; }
.low-stock-help p { margin: 0; color: #6e879d; font-size: 11px; line-height: 1.7; }
.low-stock-help strong { color: #315f82; }
.dashboard-low-stock-panel { margin-top: 18px; animation: lowStockReveal .24s ease both; }
@keyframes lowStockReveal { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
.low-stock-row { background: #fffafa; }
.low-stock-row:hover { background: #fff2f2 !important; }
.low-stock-number { color: #c33e3e !important; font-weight: 700; }
.status-pill.danger { background: #ffe6e6; color: #bd3636; }
.stat-card, .panel, .stock-item-card { border-radius: 16px; }
.stat-card { transition: transform .2s ease, box-shadow .2s ease; }
.stat-card:hover { transform: translateY(-2px); box-shadow: 0 9px 24px #1e4e7412; }
@media (max-width: 600px) {
  .low-stock-alert-banner { gap: 10px; padding: 13px; flex-wrap: wrap; }
  .alert-banner-copy { flex-basis: calc(100% - 55px); }
  .alert-banner-count { margin-left: 49px; font-size: 18px; }
  .alert-banner-arrow { margin-left: auto; }
  .low-stock-page-intro { align-items: flex-start; }
}

/* Blue + red visual theme */
:root { color: #26364a; background: #f2f7fc; }
body, .app-shell { background: #f2f7fc; }
.brand-mark, .btn-primary { background: #246da8; }
.btn-primary:hover { background: #185787; }
.login-screen { background: radial-gradient(circle at 15% 15%, #dceeff, transparent 38%), #f2f7fc; }
.login-card, .stat-card, .panel, .stock-item-card, .modal-card { border-color: #dce8f4; }
.sidebar-brand strong, .topbar h2, .welcome-row h3, .page-intro h3 { color: #1e4f78; }
.sidebar, .topbar { border-color: #dce8f4; }
.profile-box, .system-status, .login-note { background: #edf5fc; }
.avatar, .top-avatar { background: #dceeff; color: #236ba5; }
.nav-item { color: #55718b; }
.nav-item:hover, .mobile-menu-btn { background: #e8f3fc; color: #17649f; }
.nav-item.active { color: #17649f; background: #e5f2fd; box-shadow: inset 3px 0 0 #287fbd; }
.content-area { background: #f2f7fc; }
.data-tag, .count-chip { background: #e4f1fc; color: #216da8; }
th { background: #edf5fc; color: #557a99; }
th, td { border-bottom-color: #e3edf6; border-right-color: #e3edf6; }
tbody tr:hover { background: #f5faff; }
.number-cell, .login-datetime strong, .live-time { color: #216da8; }
.table-product-image, .product-thumb { background: #e7f2fc; border-color: #d5e7f6; color: #2879b5; }
.table-edit-btn { border-color: #f0caca; background: #fff0f0; color: #b83c43; }
.table-edit-btn:hover { background: #b93640; color: #fff; }
.status-pill.danger { background: #ffe7e8; color: #bc3540; }
.quick-withdraw-btn, .quick-undo-btn { border: 1px solid transparent; border-radius: 8px; padding: 7px 9px; font-size: 10px; font-weight: 700; white-space: nowrap; }
.quick-withdraw-btn { background: #fff0f0; border-color: #f2cccc; color: #b8323c; }
.quick-withdraw-btn:hover:not(:disabled) { background: #c83b45; color: white; }
.quick-undo-btn { background: #eaf3fc; border-color: #d3e5f5; color: #246da8; }
.quick-undo-btn:hover:not(:disabled) { background: #246da8; color: white; }
.quick-withdraw-btn:disabled, .quick-undo-btn:disabled { opacity: .35; cursor: not-allowed; }
.stock-action-group { display: flex; align-items: center; gap: 5px; flex-wrap: wrap; }
.toast-message.success { background: #246da8; }
.info-symbol, .receive-symbol { background: #e4f1fc; color: #246da8; }
@media (max-width: 760px) {
  .stock-table { min-width: 820px; }
  .stock-action-group { flex-direction: column; align-items: stretch; min-width: 105px; }
  .stock-action-group button { width: 100%; }
}



/* Balanced blue/red palette across the page.
   Use complete blue or red UI surfaces in different areas rather than splitting
   individual components into half-blue/half-red gradients. */
:root {
  color: #26364a;
  background: #f4f8fc;
  --theme-blue: #287fbd;
  --theme-blue-dark: #1e659a;
  --theme-blue-soft: #e8f3fc;
  --theme-red: #c83b49;
  --theme-red-dark: #a92d3b;
  --theme-red-soft: #fff0f1;
}
body, .app-shell, .content-area { background: #f4f8fc; }

/* Blue areas */
.brand-mark, .btn-primary { background: var(--theme-blue); }
.btn-primary:hover { background: var(--theme-blue-dark); }
.sidebar { background: #edf6fd; border-right-color: #d5e5f2; }
.sidebar-brand strong, .topbar h2, .welcome-row h3 { color: #245f8e; }
.nav-item { color: #526f89; }
.nav-item:hover, .mobile-menu-btn { background: var(--theme-blue-soft); color: var(--theme-blue-dark); }
.nav-item.active { color: #fff; background: var(--theme-blue); box-shadow: inset 4px 0 0 #174f7b; }
.topbar { background: #fff; border-bottom-color: #dce6f0; }
.profile-box, .system-status, .login-note { background: var(--theme-blue-soft); }
.avatar, .top-avatar { background: #dceeff; color: var(--theme-blue-dark); }
.data-tag, .count-chip { background: var(--theme-blue-soft); color: var(--theme-blue-dark); }
th { background: #e5f1fb; color: #315f82; }
th, td { border-bottom-color: #e1eaf2; border-right-color: #e1eaf2; }
tbody tr:hover { background: #f0f7fd; }
.number-cell, .login-datetime strong, .live-time { color: var(--theme-blue-dark); }
.table-product-image, .product-thumb, .info-symbol, .receive-symbol { background: #e4f1fc; border-color: #d5e7f6; color: var(--theme-blue-dark); }
.quick-undo-btn { background: var(--theme-blue-soft); border: 1px solid #cbddec; color: var(--theme-blue-dark); }
.quick-undo-btn:hover:not(:disabled) { background: var(--theme-blue); color: #fff; }
.toast-message.success { background: var(--theme-blue); }
.camera-upload-btn { background: var(--theme-blue); color: #fff; border-color: var(--theme-blue-dark); }
.camera-upload-btn:hover { background: var(--theme-blue-dark); }
.close-btn { background: var(--theme-blue-soft); color: var(--theme-blue-dark); }

/* Red areas, distributed across separate controls and panels */
.page-intro h3 { color: var(--theme-red-dark); }
.table-edit-btn { border-color: #efc3c7; background: var(--theme-red-soft); color: var(--theme-red-dark); }
.table-edit-btn:hover { background: var(--theme-red); color: #fff; }
.quick-withdraw-btn { background: var(--theme-red); border: 1px solid var(--theme-red-dark); color: #fff; }
.quick-withdraw-btn:hover:not(:disabled) { background: var(--theme-red-dark); color: #fff; }
.gallery-upload-btn { background: var(--theme-red-soft); color: var(--theme-red-dark); border-color: #efc3c7; }
.status-pill.danger { background: #ffe7e8; color: var(--theme-red-dark); }
.low-stock-total { background: var(--theme-red-soft); border-color: #efc3c7; color: var(--theme-red-dark); }
.low-stock-alert-banner { background: #fff5f5; border-color: #f0d0d3; border-left-color: var(--theme-red); }
.low-stock-alert-banner .alert-banner-icon { background: #ffe2e5; color: var(--theme-red-dark); }
.low-stock-alert-banner .alert-banner-copy strong,
.low-stock-alert-banner .alert-banner-count,
.low-stock-alert-banner .alert-banner-arrow { color: var(--theme-red-dark); }
.low-stock-row { background: #fffafa; }
.low-stock-row:hover { background: #fff1f2 !important; }
.low-stock-number { color: var(--theme-red) !important; }
.product-name-trigger { display: inline; padding: 3px 0; border: 0; background: transparent; color: var(--theme-blue-dark); font: inherit; font-weight: 750; text-align: left; cursor: pointer; text-decoration: underline; text-decoration-color: #e8a8ae; text-underline-offset: 4px; }
.product-name-trigger:hover { color: var(--theme-red-dark); text-decoration-color: currentColor; }
.card-name-trigger { font-size: inherit; }
.upload-image-btn { margin-top: 8px; }
.login-screen { background: radial-gradient(circle at 15% 15%, #dceeff, transparent 38%), radial-gradient(circle at 85% 85%, #ffe1e4, transparent 38%), #f4f8fc; }
.login-card, .stat-card, .panel, .stock-item-card, .modal-card { border-color: #dce8f4; }
.modal-card { box-shadow: 0 22px 70px #173c5a24; }
@media (max-width: 760px) {
  .edit-product-modal { max-height: 94vh; overflow-y: auto; }
  .image-preview { min-height: 220px; }
  .camera-upload-btn, .gallery-upload-btn { min-height: 46px; font-size: 13px; }
  .stock-table { min-width: 820px; }
  .stock-action-group { flex-direction: column; align-items: stretch; min-width: 105px; }
  .stock-action-group button { width: 100%; }
}

.history-count {
  display: block;
  margin-top: 3px;
  color: var(--muted, #718096);
  font-size: 11px;
}
</style>
