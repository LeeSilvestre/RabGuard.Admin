<template>
  <main>
    <div class="top-container">
      <div class="dashboard">
        <hr />
      </div>
    </div>
    <div class="wrapper">
            <!-- Slimmer greeting container with aligned text and overlapping image -->
            <div class="greeting-container">
        <div class="greeting-text">
          <h1>{{ timeBasedGreeting }}</h1>
          <p>Have a Nice Day at Work!</p>
        </div>
        <img src="@/assets/working.svg" alt="Person working on laptop" class="greeting-image" />
      </div>
      <div class="stats-cards">
        <div class="stat-card">
          <div class="icon-container">
            <i class="fas fa-user-plus"></i>
          </div>
          <div class="text-container">
            <h2>New Patients</h2>
            <span>{{ NoDosePatients }}</span>
          </div>
        </div>
        <div class="stat-card">
          <div class="icon-container">
            <i class="fas fa-syringe"></i>
          </div>
          <div class="text-container">
            <h2>First Dose</h2>
            <span>{{ OneDosePatients }}</span>
          </div>
        </div>
        <div class="stat-card">
          <div class="icon-container">
            <i class="fas fa-user-clock"></i>
          </div>
          <div class="text-container">
            <h2>Follow-up</h2>
            <span>{{ FollowupPatients }}</span>
          </div>
        </div>
        <div class="stat-card">
          <div class="icon-container">
            <i class="fas fa-calendar-day"></i>
          </div>
          <div class="text-container">
            <h2>Today's Schedule</h2>
            <span>{{ todayPatients }}</span>
          </div>
        </div>
        <div class="stat-card">
          <div class="icon-container">
            <i class="fas fa-users"></i>
          </div>
          <div class="text-container">
            <h2>In Queue</h2>
            <span>{{ queuedPatients }}</span>
          </div>
        </div>
      </div>

      <div class="chart-appointment-container">
        <div class="chart-container">
          <div class="chart-content">
            <h5 class="chart-title">Patient Chart</h5>
            <canvas ref="patientSummaryChart"></canvas>
          </div>
        </div>

      
          <div class="card appointment-card with-border">
            <div class="card-header professional-header">
              <h5 class="card-title">Scheduled Today</h5>
            </div>
            <div class="card-body">
              <table class="table table-hover">
                <thead>
                  <tr>
                    <th>#</th>
                    <th>Patient Name</th>
                    <th>Address (in Olongapo)</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="(appointment, index) in todayAppointments" :key="index">
                    <th>{{ index + 1 + (currentPage - 1) * itemsPerPage }}</th>
                    <td>{{ appointment.patient }}</td>
                    <td>{{ appointment.place }}</td>
                  </tr>
                </tbody>
              </table>
              <div class="pagination">
                <button @click="prevPage" :disabled="currentPage === 1">
                  <i class="fas fa-chevron-left"></i>
                </button>
                <span>Page {{ currentPage }} of {{ totalPages }}</span>
                <button @click="nextPage" :disabled="currentPage === totalPages">
                  <i class="fas fa-chevron-right"></i>
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
  </main>
</template>



<script>
import Chart from 'chart.js/auto'; 
import axios from 'axios'; 

export default {
  data() {
    return {
      todayPatients: 0,
      NoDosePatients: 0,
      OneDosePatients: 0,
      FollowupPatients: 0,
      queuedPatients: 0,
      appointments: [],
      currentPage: 1,
      itemsPerPage: 10,
      searchTerm: '',
      users: [], 
    };
  },
  
  computed: {
    totalPages() {
      return Math.ceil(this.appointments.length / this.itemsPerPage);
    },
    filteredAppointments() {
      return this.paginatedAppointments.filter(appointment =>
        appointment.patient.toLowerCase().includes(this.searchTerm.toLowerCase())
      );
    },
    paginatedAppointments() {
      const start = (this.currentPage - 1) * this.itemsPerPage;
      return this.appointments.slice(start, start + this.itemsPerPage);
    },
    todayAppointmentsCount() {
    return this.appointments.filter(
      appointment => appointment.status.toLowerCase() === 'on going' 
    ).length;
  },
  timeBasedGreeting() {
    const hour = new Date().getHours();
    if (hour >= 0 && hour < 12) {
      return 'Good Morning!';
    } else if (hour >= 12 && hour < 18) {
      return 'Good Afternoon!';
    } else {
      return 'Good Evening!';
    }
  }
  },
  methods: {
    async fetchTodaysAppointments() {
      try {
        const recordResponse = await axios.get('http://127.0.0.1:8000/api/record');
        const userResponse = await axios.get('http://127.0.0.1:8000/api/user');
        
        this.users = userResponse.data;
        const today = new Date().toISOString().split('T')[0];  // Get today's date in YYYY-MM-DD format

        console.log('Today\'s date:', today);
        
        // Filter appointments for today's dates (date3, date7, date28)
        this.todayAppointments = recordResponse.data
          .filter(patient => patient.status !== 4)
          .map(vaccinationRecord => {
            const user = this.users.find(user => user.user_id === vaccinationRecord.user_id);
            return {
              patient: `${user.fname} ${user.lname}`,
              place: vaccinationRecord.expplace,
              date3: vaccinationRecord.date3.split('T')[0],  // Strip time from date3
              date7: vaccinationRecord.date7.split('T')[0],  // Strip time from date7
              date28: vaccinationRecord.date28.split('T')[0], // Strip time from date28
              day3: vaccinationRecord.day3,
              day7: vaccinationRecord.day7,
              day28: vaccinationRecord.day28,
              status: vaccinationRecord.status
            };
          })
          .filter(appointment => 
          (appointment.date0 === today) ||
          (appointment.day3 === 0 && appointment.date3 === today) ||
          (appointment.day7 === 0 && appointment.date7 === today) ||
          (appointment.day28 === 0 && appointment.date28 === today)
          );

        console.log('Today\'s appointments:', this.todayAppointments);
        
        this.todayPatients = this.todayAppointments.length;
      } catch (error) {
        console.error('Error fetching today\'s appointments:', error);
      }
    },
    async fetchTotalPatients() {
      try {
        const response = await axios.get('http://127.0.0.1:8000/api/record');
        if (response.data && Array.isArray(response.data)) {
          const today = new Date().toISOString().split('T')[0];
          this.todayPatients = response.data.filter(patient => {
            return patient.status !== 4 && 
              ((patient.date0 === today) ||
               (patient.day3 === 0 && patient.date3 === today) ||
               (patient.day7 === 0 && patient.date7 === today) ||
               (patient.day28 === 0 && patient.date28 === today));
          }).length;
          this.NoDosePatients = response.data.filter(patient => patient.status == 0).length;
          this.OneDosePatients = response.data.filter(patient => patient.status == 1).length;
          this.FollowupPatients = response.data.filter(patient => patient.status == 5 || patient.status == 3).length;
          this.queuedPatients = response.data.filter(patient => patient.status == 2).length;
        }
      } catch (error) {
        console.error('Error fetching total patients:', error);
      }
    },
    renderCharts() {
      this.renderPatientSummaryChart();
    },
    renderPatientSummaryChart() {
      const patientData = [
        this.NoDosePatients, 
        this.OneDosePatients, 
        this.FollowupPatients, 
        this.queuedPatients, 
        this.todayPatients
      ];
      const ctx = this.$refs.patientSummaryChart.getContext('2d');
      new Chart(ctx, {
        type: 'doughnut',
        data: {
          labels: ['New Patients', 'First Dose', 'Follow-up', 'In Queue', 'Today\'s Schedule'],
          datasets: [
            {
              label: 'Patients Summary',
              backgroundColor: ['#4CAF50', '#FF9800', '#F44336', '#2196F3', '#9C27B0'],
              data: patientData,
            },
          ],
        },
        options: {
          responsive: true,
          plugins: {
            legend: {
              position: 'right',
              labels: {
                color: '#333',
                font: {
                  size: 14,
                  weight: '600',
                  family: "'Quicksand', sans-serif"
                },
                padding: 20,
                usePointStyle: true,
                boxWidth: 10
              }
            },
            tooltip: {
              enabled: true,
              backgroundColor: 'rgba(255, 255, 255, 0.9)',
              titleColor: '#333',
              titleFont: {
                size: 14,
                weight: '600',
                family: "'Quicksand', sans-serif"
              },
              bodyColor: '#666',
              bodyFont: {
                size: 13,
                family: "'Quicksand', sans-serif"
              },
              borderColor: '#e0e0e0',
              borderWidth: 1,
              padding: 12,
              displayColors: true,
              callbacks: {
                label: function(context) {
                  const label = context.label || '';
                  const value = context.raw || 0;
                  return `${label}: ${value} patients`;
                }
              }
            }
          },
          cutout: '60%',
          layout: {
            padding: {
              top: 20,
              bottom: 20,
              left: 20,
              right: 20
            }
          }
        },
      });
    },
    nextPage() {
      if (this.currentPage < this.totalPages) {
        this.currentPage++;
      }
    },
    prevPage() {
      if (this.currentPage > 1) {
        this.currentPage--;
      }
    },
    statusClass(status) {
      return {
        'status-done': status === 'Done',
        'status-ongoing': status === 'On going',
      };
    },
  },
  mounted() {
    console.log('Mounted lifecycle hook triggered');
    this.$nextTick(() => {
      this.fetchTodaysAppointments().then(() => {
        console.log('Today\'s Appointments after fetch:', this.todayAppointments);
        this.fetchTotalPatients().then(() => {
          this.renderCharts();
        });
      });
    });
  },
};
</script>

<style>
/* Base styles */
.bg-title {
  z-index: -1;
  position: absolute;
  opacity: 10%;
  margin-top: -40px;
  font-size: 100px;
  top: 0;
  right: 0;
  margin: 0;
  font-family: Impact, fantasy;
  margin-right: 1rem;
}

.top-container {
  display: flex;
  margin: 0.5rem;
  padding-top: 2%;
  position: relative;
}
.greeting-container {
  display: flex;
  align-items: center;
  background: white;
  padding: 40px;
  border-radius: 10px;
  margin: 20px 30px;
  border: 1px solid #e0e0e0;
  box-shadow: 0 2px 8px rgba(22, 157, 83, 0.06);
}
.greeting-text {
  text-align: left;
  margin-left: 20px;
  color: #2c3e50;
}
.greeting-text h1 {
  font-size: 2rem;
  color: #2c3e50;
  margin: 0;
}

.greeting-text p {
  color: #2c3e50;
  font-size: 1rem;
  margin: 3px 0 0;
}

.greeting-image {
  position: absolute;
  right: -30px; /* Adjust as needed to control overlap */
  width: 300px; /* Increase width to make it larger */
  height: auto;
  margin-right: 15%;


}
.wrapper {
  overflow-y: hidden;
}
.dashboard {
  display: flex;
  align-items: center;
  flex: 1;
}

.dashboard .text {
  margin-left: 1rem;
  color: var(--dark);
  font-size: 1.5rem;
  font-weight: 900;
}

.dashboard i {
  color: var(--dark);
  font-size: 2.5rem;
  position: relative;
}

/* Improved Stats Card */
.stats-cards {
  display: flex;
  justify-content: space-between;
  margin-bottom: 2rem;
}

.stat-card {
  display: flex;
  align-items: center;
  background: white;
  color: #222;
  padding: 1.5rem;
  border-radius: 12px;
  border: none;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  width: 30%;
  position: relative;
  margin-left: 30px;
  margin-right: 20px;
  transition: all 0.3s ease;
  overflow: hidden;
}

.stat-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 4px;
  background: linear-gradient(to right, rgba(255,255,255,0.5), rgba(255,255,255,0));
}

.stat-card:nth-child(1) {
  background: linear-gradient(135deg, #4CAF50 0%, #43A047 100%);
}

.stat-card:nth-child(2) {
  background: linear-gradient(135deg, #FF9800 0%, #F57C00 100%);
}

.stat-card:nth-child(3) {
  background: linear-gradient(135deg, #F44336 0%, #E53935 100%);
}

.stat-card:nth-child(4) {
  background: linear-gradient(135deg, #9C27B0 0%, #8E24AA 100%);
}

.stat-card:nth-child(5) {
  background: linear-gradient(135deg, #2196F3 0%, #1E88E5 100%);
}

.stat-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
}

.icon-container {
  margin-right: 1.2rem;
  background-color: rgba(255, 255, 255, 0.2);
  width: 56px;
  height: 56px;
  border-radius: 12px;
  display: flex;
  justify-content: center;
  align-items: center;
  backdrop-filter: blur(4px);
}

.icon-container i {
  color: white;
  font-size: 1.5rem;
}

.text-container {
  text-align: left;
  flex: 1;
}

.text-container h2 {
  font-size: 0.9rem;
  margin: 0 0 0.5rem 0;
  font-weight: 600;
  color: rgba(255, 255, 255, 0.9);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.text-container span {
  font-size: 1.75rem;
  font-weight: 700;
  color: white;
  display: block;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.chart-appointment-container {
  display: flex;
  justify-content: space-between;
  margin: 20px 20px 20px 0;
  gap: 20px;
}

/* Chart Container Styles */
.chart-container {
  flex: 0 0 400px;
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  border: 1px solid #e0e0e0;
  margin-right: 10px;
  margin-left: 30px;
  height: 400px;
}

.chart-content {
  text-align: center;
  padding: 1rem;
  color: #333;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.chart-title {
  color: #333;
  font-size: 1.25rem;
  font-weight: 600;
  margin: 0 0 1rem 0;
}

canvas {
  max-height: 320px;
  width: 100% !important;
  height: 100% !important;
}

/* Improved Today's Appointments Card */
.appointment-card {
  flex: 1;
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  border: 1px solid #e0e0e0;
}

.card-header {
  margin-bottom: 1.5rem;
  border-bottom: 1px solid #e0e0e0;
  padding-bottom: 1rem;
}

.card-title {
  font-size: 1.25rem;
  font-weight: 600;
  margin: 0;
  color: #333;
}

/* Table Styles */
.table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
}

.table th {
  background-color: #f8f9fa;
  color: #666;
  font-weight: 600;
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  padding: 1rem;
  border-bottom: 2px solid #e0e0e0;
}

.table td {
  padding: 1rem;
  color: #333;
  font-size: 0.95rem;
  border-bottom: 1px solid #e0e0e0;
}

.table tbody tr:hover {
  background-color: #f8f9fa;
}

/* Pagination Styles */
.pagination {
  margin-top: 1.5rem;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
}

.pagination button {
  padding: 0.5rem 1rem;
  border: 1px solid #e0e0e0;
  background-color: white;
  color: #666;
  cursor: pointer;
  border-radius: 6px;
  transition: all 0.3s ease;
}

.pagination button:hover:not(:disabled) {
  background-color: #f8f9fa;
  border-color: #169d53;
  color: #169d53;
}

.pagination button:disabled {
  background-color: #f8f9fa;
  border-color: #e0e0e0;
  color: #999;
  cursor: not-allowed;
}

.pagination span {
  color: #666;
  font-size: 0.95rem;
}

/* Responsive Styles */
@media (max-width: 768px) {
  .stats-cards {
    flex-direction: column;
  }

  .stat-card {
    width: 100%;
    margin-bottom: 1rem;
  }
}
  @media (max-width: 1024px) {
  .chart-appointment-container {
    flex-direction: column;
  }

  .chart-container, .appointment-card {
    width: 100%;
    margin-bottom: 1rem;
  }
}

.stats-cards .stat-card:nth-child(1) .icon-container i {
  color: #169d53; /* Green */
}
.stats-cards .stat-card:nth-child(2) .icon-container i {
  color: #ff9800; /* Orange */
}
.stats-cards .stat-card:nth-child(3) .icon-container i {
  color: #2196f3; /* Blue */
}
.stats-cards .stat-card:nth-child(4) .icon-container i {
  color: #9c27b0; /* Purple */
}
.stats-cards .stat-card:nth-child(5) .icon-container i {
  color: #e91e63; /* Pink */
}

</style>
