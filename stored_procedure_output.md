### Daily Appointment Report by Doctor
#### GetDailyAppointmentReportByDoctor
**Command**
`CALL GetDailyAppointmentReportByDoctor('2025-04-15');`
**Result**
doctor_name, appointment_time, status, patient_name, patient_phone
Dr. Ava Hall	2025-04-15 11:00:00.000000	1	Lucas Turner	889-666-6666
Dr. Ava Hall	2025-04-15 11:00:00.000000	1	Lucas Turner	889-666-6666
Dr. Ava Hall	2025-04-15 11:00:00.000000	1	Lucas Turner	889-666-6666
Dr. Mark Johnson	2025-04-15 12:00:00.000000	1	Michael Jordan	888-444-4444
Dr. Mark Johnson	2025-04-15 12:00:00.000000	1	Michael Jordan	888-444-4444
Dr. Mark Johnson	2025-04-15 12:00:00.000000	1	Michael Jordan	888-444-4444
Dr. Mark Johnson	2025-04-15 13:00:00.000000	1	Olivia Moon	888-555-5555
Dr. Mark Johnson	2025-04-15 13:00:00.000000	1	Olivia Moon	888-555-5555
Dr. Mark Johnson	2025-04-15 13:00:00.000000	1	Olivia Moon	888-555-5555


### Doctor with Most Patients By Month
#### GetDoctorWithMostPatientsByMonth
**Command:**
`CALL GetDoctorWithMostPatientsByMonth(4, 2025);`
**Result**
doctor_id, patients_seen
'2', '93'

### Doctor with Most Patients by Year
#### GetDoctorWithMostPatientsByYear
**Command**
`CALL GetDoctorWithMostPatientsByYear(2025);`
**Result**
doctor_id, patients_seen
'1', '102'



