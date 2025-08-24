
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Professional Resume Builder</title>
    <link rel="stylesheet" href="styles.css">
    <link rel="stylesheet" href="print.css" media="print">
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
</head>
<body>
    <div class="app-container">
        <!-- Header -->
        <header class="header">
            <div class="header-content">
                <h1><i class="fas fa-file-alt"></i> Resume Builder</h1>
                <div class="header-actions">
                    <select id="template-selector" class="template-selector">
                        <option value="modern">Modern Template</option>
                        <option value="classic">Classic Template</option>
                        <option value="creative">Creative Template</option>
                        <option value="minimal">Minimal Template</option>
                    </select>
                    <button id="save-btn" class="btn btn-secondary">
                        <i class="fas fa-save"></i> Save Progress
                    </button>
                    <button id="print-btn" class="btn btn-primary">
                        <i class="fas fa-print"></i> Print Resume
                    </button>
                    <button id="clear-btn" class="btn btn-danger">
                        <i class="fas fa-trash"></i> Clear All
                    </button>
                </div>
            </div>
        </header>

        <!-- Main Content -->
        <main class="main-content">
            <!-- Form Panel -->
            <div class="form-panel">
                <div class="form-container">
                    <!-- Progress Indicator -->
                    <div class="progress-indicator">
                        <div class="progress-step active" data-step="personal">
                            <i class="fas fa-user"></i>
                            <span>Personal</span>
                        </div>
                        <div class="progress-step" data-step="experience">
                            <i class="fas fa-briefcase"></i>
                            <span>Experience</span>
                        </div>
                        <div class="progress-step" data-step="education">
                            <i class="fas fa-graduation-cap"></i>
                            <span>Education</span>
                        </div>
                        <div class="progress-step" data-step="skills">
                            <i class="fas fa-cogs"></i>
                            <span>Skills</span>
                        </div>
                    </div>

                    <!-- Form Sections -->
                    <form id="resume-form" class="resume-form">
                        <!-- Personal Information Section -->
                        <section class="form-section active" id="personal-section">
                            <h2><i class="fas fa-user"></i> Personal Information</h2>
                            
                            <div class="form-group">
                                <label for="full-name">Full Name *</label>
                                <input type="text" id="full-name" name="fullName" required>
                                <span class="error-message" id="full-name-error"></span>
                            </div>

                            <div class="form-row">
                                <div class="form-group">
                                    <label for="email">Email Address *</label>
                                    <input type="email" id="email" name="email" required>
                                    <span class="error-message" id="email-error"></span>
                                </div>
                                <div class="form-group">
                                    <label for="phone">Phone Number *</label>
                                    <input type="tel" id="phone" name="phone" required>
                                    <span class="error-message" id="phone-error"></span>
                                </div>
                            </div>

                            <div class="form-row">
                                <div class="form-group">
                                    <label for="city">City</label>
                                    <input type="text" id="city" name="city">
                                </div>
                                <div class="form-group">
                                    <label for="state">State/Province</label>
                                    <input type="text" id="state" name="state">
                                </div>
                            </div>

                            <div class="form-group">
                                <label for="linkedin">LinkedIn Profile</label>
                                <input type="url" id="linkedin" name="linkedin" placeholder="https://linkedin.com/in/yourprofile">
                            </div>

                            <div class="form-group">
                                <label for="website">Personal Website</label>
                                <input type="url" id="website" name="website" placeholder="https://yourwebsite.com">
                            </div>

                            <div class="form-group">
                                <label for="summary">Professional Summary</label>
                                <textarea id="summary" name="summary" rows="4" placeholder="Brief overview of your professional background and key strengths..."></textarea>
                            </div>
                        </section>

                        <!-- Experience Section -->
                        <section class="form-section" id="experience-section">
                            <div class="section-header">
                                <h2><i class="fas fa-briefcase"></i> Work Experience</h2>
                                <button type="button" id="add-experience" class="btn btn-secondary">
                                    <i class="fas fa-plus"></i> Add Experience
                                </button>
                            </div>

                            <div id="experience-container">
                                <!-- Experience entries will be dynamically added here -->
                            </div>
                        </section>

                        <!-- Education Section -->
                        <section class="form-section" id="education-section">
                            <div class="section-header">
                                <h2><i class="fas fa-graduation-cap"></i> Education</h2>
                                <button type="button" id="add-education" class="btn btn-secondary">
                                    <i class="fas fa-plus"></i> Add Education
                                </button>
                            </div>

                            <div id="education-container">
                                <!-- Education entries will be dynamically added here -->
                            </div>
                        </section>

                        <!-- Skills Section -->
                        <section class="form-section" id="skills-section">
                            <h2><i class="fas fa-cogs"></i> Skills & Competencies</h2>
                            
                            <div class="form-group">
                                <label for="technical-skills">Technical Skills</label>
                                <textarea id="technical-skills" name="technicalSkills" rows="3" placeholder="JavaScript, Python, React, Node.js, SQL, etc."></textarea>
                                <small class="form-help">Separate skills with commas</small>
                            </div>

                            <div class="form-group">
                                <label for="soft-skills">Soft Skills</label>
                                <textarea id="soft-skills" name="softSkills" rows="3" placeholder="Leadership, Communication, Problem Solving, etc."></textarea>
                                <small class="form-help">Separate skills with commas</small>
                            </div>

                            <div class="form-group">
                                <label for="languages">Languages</label>
                                <textarea id="languages" name="languages" rows="2" placeholder="English (Native), Spanish (Fluent), etc."></textarea>
                                <small class="form-help">Include proficiency level</small>
                            </div>

                            <div class="form-group">
                                <label for="certifications">Certifications</label>
                                <textarea id="certifications" name="certifications" rows="3" placeholder="AWS Certified Solutions Architect, PMP, etc."></textarea>
                                <small class="form-help">One per line</small>
                            </div>
                        </section>

                        <!-- Navigation Buttons -->
                        <div class="form-navigation">
                            <button type="button" id="prev-btn" class="btn btn-secondary" style="display: none;">
                                <i class="fas fa-chevron-left"></i> Previous
                            </button>
                            <button type="button" id="next-btn" class="btn btn-primary">
                                Next <i class="fas fa-chevron-right"></i>
                            </button>
                        </div>
                    </form>
                </div>
            </div>

            <!-- Preview Panel -->
            <div class="preview-panel">
                <div class="preview-header">
                    <h3><i class="fas fa-eye"></i> Live Preview</h3>
                    <div class="preview-actions">
                        <button id="zoom-out" class="btn btn-icon" title="Zoom Out">
                            <i class="fas fa-search-minus"></i>
                        </button>
                        <span id="zoom-level">100%</span>
                        <button id="zoom-in" class="btn btn-icon" title="Zoom In">
                            <i class="fas fa-search-plus"></i>
                        </button>
                    </div>
                </div>
                <div class="preview-container">
                    <div id="resume-preview" class="resume-preview">
                        <!-- Resume preview will be rendered here -->
                    </div>
                </div>
            </div>
        </main>

        <!-- Loading Overlay -->
        <div id="loading-overlay" class="loading-overlay" style="display: none;">
            <div class="loading-spinner">
                <i class="fas fa-spinner fa-spin"></i>
                <p>Preparing your resume...</p>
            </div>
        </div>

        <!-- Confirmation Modal -->
        <div id="confirmation-modal" class="modal" style="display: none;">
            <div class="modal-content">
                <div class="modal-header">
                    <h3>Confirm Action</h3>
                    <button class="modal-close" id="modal-close">
                        <i class="fas fa-times"></i>
                    </button>
                </div>
                <div class="modal-body">
                    <p id="modal-message">Are you sure you want to perform this action?</p>
                </div>
                <div class="modal-footer">
                    <button id="modal-cancel" class="btn btn-secondary">Cancel</button>
                    <button id="modal-confirm" class="btn btn-danger">Confirm</button>
                </div>
            </div>
        </div>

        <!-- Success Toast -->
        <div id="success-toast" class="toast success" style="display: none;">
            <i class="fas fa-check-circle"></i>
            <span id="success-message">Action completed successfully!</span>
        </div>

        <!-- Error Toast -->
        <div id="error-toast" class="toast error" style="display: none;">
            <i class="fas fa-exclamation-circle"></i>
            <span id="error-message">An error occurred. Please try again.</span>
        </div>
    </div>

    <script src="templates.js"></script>
    <script src="script.js"></script>
</body>
</html>
