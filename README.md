# Driver Training Services

Driver education platform built on Clarity that manages course enrollment, progress tracking, skills assessments, and certification issuance. Designed for driver training companies that need verifiable records of student achievement and certification validity.

Students can self-enroll in active courses, instructors track progress and conduct assessments, and administrators issue certifications based on passing scores. The contract enforces a logical workflow: students must complete coursework before assessments, and pass assessments before receiving certifications.

Certifications include expiry dates calculated in block height, making it easy to verify if a certification is still valid. The platform supports certification revocation and course status management. Using composite keys (student + course-id) allows each student to earn multiple certifications across different courses while preventing duplicate enrollments.
