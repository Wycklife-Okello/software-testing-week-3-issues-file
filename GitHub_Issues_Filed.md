## 🧾 GitHub Issues Filed

### 1. Clarify visual display requirement for images
**File:** requirements.md  
**Section:** FR1.3  
**Description:** The phrase “look good visually” is subjective. Developers may interpret this differently.  
**Recommendation:** Specify measurable criteria such as maintaining aspect ratio and minimum resolution.

---

### 2. Complete and clarify compatibility requirement (NFR3.4.1)
**File:** requirements.md  
**Section:** NFR3.4.1  
**Description:** The statement is incomplete ("modern w..."). It likely refers to modern web browsers.  
**Recommendation:** Update to “The gallery must function correctly on modern web browsers (latest versions of Chrome, Firefox, Edge, and Safari).”

---

### 3. Add keyboard navigation support under Accessibility
**File:** requirements.md  
**Section:** NFR3.3  
**Description:** Accessibility requirements mention screen readers but omit keyboard navigation.  
**Recommendation:** Add “NFR3.3.3: The gallery must support keyboard navigation (e.g., Enter, Esc to open/close lightbox).”

---

### 4. Define measurable performance targets
**File:** requirements.md  
**Section:** NFR3.1.1  
**Description:** The term “reasonably fast” is vague and not measurable.  
**Recommendation:** Define a clear benchmark such as “The gallery should load within 2 seconds on a standard 4G connection.”

---

### 5. Add security-related non-functional requirements
**File:** requirements.md  
**Section:** 3.5 Security (new)  
**Description:** No security requirements are specified. External image URLs may introduce risks.  
**Recommendation:** Add security requirements ensuring only trusted image sources and input sanitization.

---

### 6. Maintain consistent numbering and formatting
**File:** requirements.md  
**Section:** All sections  
**Description:** Section numbering is incomplete and inconsistent due to truncation.  
**Recommendation:** Ensure numbering continuity (e.g., 3.5 Security, 3.6 Future Enhancements).

