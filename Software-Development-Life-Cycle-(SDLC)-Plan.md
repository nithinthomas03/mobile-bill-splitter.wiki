# Software Development Life Cycle (SDLC) Plan

Complete **16-week development plan** for Mobile Bill Splitter application with realistic time commitment.

---

## 📋 Table of Contents

1. [Project Overview](#-project-overview)
2. [Time Commitment & Schedule](#-time-commitment--schedule)
3. [Timeline Summary](#-timeline-summary)
4. [Phase 1: Planning & Setup](#-phase-1-planning--setup-weeks-1-2)
5. [Phase 2: Core Development](#-phase-2-core-development-weeks-3-10)
6. [Phase 3: Email Integration](#-phase-3-email-integration-weeks-11-12)
7. [Phase 4: Testing & Polish](#-phase-4-testing--polish-weeks-13-15)
8. [Phase 5: Deployment](#-phase-5-deployment-week-16)
9. [Success Metrics](#-success-metrics)
10. [Tips for Part-Time Development](#-tips-for-part-time-development)

---

## 🎯 Project Overview

### Purpose
Develop a web application that automates mobile bill splitting among family members, eliminating manual calculations and streamlining payment notifications.

### Scope

**In Scope:**
- User authentication (email/password)
- Member management (CRUD operations)
- Manual statement entry and calculations
- Email notifications via SendGrid
- Historical statement tracking
- Mobile-responsive UI

**Out of Scope (Future Versions):**
- PDF upload and automatic parsing
- SMS notifications
- Mobile native apps (iOS/Android)

### Success Criteria
- ✅ All core features implemented and working
- ✅ Application deployed and accessible
- ✅ Basic testing complete
- ✅ Documentation sufficient for users
- ✅ Can process monthly bills reliably

---

## ⏰ Time Commitment & Schedule

### Weekly Time Availability

| Day | Available Time | Weekly Total |
|-----|---------------|--------------|
| **Monday** | 1 hour | |
| **Tuesday** | 1 hour | |
| **Wednesday** | 1 hour | |
| **Thursday** | 1 hour | |
| **Friday** | 1 hour | |
| **Saturday** | 2 hours | |
| **Sunday** | 2 hours | |
| **Total** | | **9 hours/week** |

### Project Duration
- **Total Weeks:** 16 weeks (~4 months)
- **Total Hours:** 144 hours (16 weeks × 9 hours/week)
- **Expected Completion:** ~4 months from start

### Realistic Expectations

> 💡 **Important:** This is a learning project. The timeline accounts for:
> - Learning new technologies (Firebase, React)
> - Debugging and troubleshooting
> - Life interruptions (sick days, busy weeks)
> - Natural breaks for rest and reflection

**Built-in Buffer:** ~20% buffer time included for unexpected delays

---

## 📅 Timeline Summary
```
┌─────────────────────────────────────────────────┐
│         16-Week Development Plan                 │
│         (9 hours/week)                           │
├─────────────────────────────────────────────────┤
│ Weeks 1-2:   Planning & Environment Setup       │
│ Weeks 3-5:   Authentication System              │
│ Weeks 6-8:   Member Management                  │
│ Weeks 9-10:  Statement Management               │
│ Weeks 11-12: Email Integration                  │
│ Weeks 13-15: Testing & Polish                   │
│ Week 16:     Deployment & Documentation         │
└─────────────────────────────────────────────────┘
```

### Phase Breakdown

| Phase | Weeks | Hours | Deliverables |
|-------|-------|-------|--------------|
| **1. Planning & Setup** | 2 | 18 | Environment ready, requirements documented |
| **2. Core Development** | 8 | 72 | Auth, members, statements working |
| **3. Email Integration** | 2 | 18 | Notifications sending successfully |
| **4. Testing & Polish** | 3 | 27 | Bug-free, polished UI |
| **5. Deployment** | 1 | 9 | Live production application |
| **Total** | **16** | **144** | **Complete working application** |

---

## 📝 Phase 1: Planning & Setup (Weeks 1-2)

**Duration:** 2 weeks (18 hours total)  
**Goal:** Complete planning, design, and development environment setup

---

### Week 1: Planning & Requirements (9 hours)

#### Monday (1 hour): Project Setup
```
Tasks:
□ Review project scope and requirements
□ Read through SDLC plan thoroughly
□ Create GitHub repository
□ Initialize README.md with project description

Deliverable: GitHub repo created
```

#### Tuesday (1 hour): User Stories
```
Tasks:
□ Write user stories for authentication (4 stories)
□ Write user stories for member management (4 stories)
□ Prioritize using MoSCoW method

Deliverable: User stories documented in GitHub Issues
```

#### Wednesday (1 hour): User Stories Continued
```
Tasks:
□ Write user stories for statements (4 stories)
□ Write user stories for email notifications (2 stories)
□ Add acceptance criteria to all stories

Deliverable: Complete user story backlog (14 stories)
```

#### Thursday (1 hour): Database Design
```
Tasks:
□ Sketch out data model on paper
□ Define Members collection schema
□ Define Statements collection schema
□ Define MemberBills collection schema

Deliverable: Database schema documented
```

#### Friday (1 hour): Wireframes - Sketching
```
Tasks:
□ Sketch login/signup screens on paper
□ Sketch dashboard layout
□ Sketch member list screen
□ Take photos of sketches for reference

Deliverable: Paper wireframes
```

#### Saturday (2 hours): Wireframes - Digital
```
Tasks:
□ Create digital wireframes in Figma (or draw.io)
□ Design login/signup screens
□ Design dashboard
□ Design member management screen

Deliverable: Digital wireframes (4-5 screens)
```

#### Sunday (2 hours): Technical Planning
```
Tasks:
□ List all technologies needed (React, Firebase, etc.)
□ Read Firebase quickstart guide
□ Read Vite documentation overview
□ Document technical architecture

Deliverable: Tech stack documented
```

**Week 1 Checkpoint:**
- ✅ User stories written (14 stories)
- ✅ Database schema designed
- ✅ Wireframes created
- ✅ Technical plan documented

---

### Week 2: Environment Setup (9 hours)

#### Monday (1 hour): Install Prerequisites
```
Tasks:
□ Install Node.js 18+
□ Install Git
□ Verify installations with --version commands
□ Install VS Code (if not already installed)

Deliverable: Development tools installed

Commands to run:
node --version
npm --version
git --version
```

#### Tuesday (1 hour): Firebase Account Setup
```
Tasks:
□ Create Firebase account
□ Create new Firebase project: "mobile-bill-splitter"
□ Enable Authentication (Email/Password)
□ Take screenshots of configuration for reference

Deliverable: Firebase project created
```

#### Wednesday (1 hour): Firebase Configuration Continued
```
Tasks:
□ Create Firestore database (test mode for now)
□ Create Storage bucket
□ Copy Firebase configuration to notepad
□ Enable Cloud Functions (upgrade to Blaze plan)

Deliverable: Firebase services enabled
```

#### Thursday (1 hour): SendGrid Setup
```
Tasks:
□ Create SendGrid account (free tier)
□ Verify your email address
□ Create and verify sender email
□ Create API key and save securely

Deliverable: SendGrid configured
```

#### Friday (1 hour): Create React Project
```
Tasks:
□ Create project: npm create vite@latest mobile-bill-splitter
□ Choose React + JavaScript
□ Navigate into folder and run npm install
□ Start dev server (npm run dev) and verify it works

Deliverable: React project initialized

Commands:
npm create vite@latest mobile-bill-splitter -- --template react
cd mobile-bill-splitter
npm install
npm run dev
```

#### Saturday (2 hours): Configure Project
```
Tasks:
□ Install dependencies: firebase, react-router-dom, etc.
□ Install Tailwind CSS
□ Create .env.local file with Firebase config
□ Create basic folder structure (src/components, src/hooks, etc.)
□ Test that everything works

Deliverable: Project configured and ready for development

Commands:
npm install firebase react-router-dom react-hot-toast lucide-react
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

#### Sunday (2 hours): Firebase CLI & Initial Setup
```
Tasks:
□ Install Firebase CLI: npm install -g firebase-tools
□ Login: firebase login
□ Initialize Firebase: firebase init
□ Select Firestore, Functions, Hosting
□ Create src/lib/firebase.js with configuration
□ Test Firebase connection

Deliverable: Firebase CLI configured, initial connection working

Commands:
npm install -g firebase-tools
firebase login
firebase init
```

**Week 2 Checkpoint:**
- ✅ All tools installed
- ✅ Firebase project configured
- ✅ SendGrid ready
- ✅ React project initialized
- ✅ Firebase CLI setup complete

**Phase 1 Complete! 🎉**
- Total time spent: 18 hours
- Ready to start coding!

---

## 👤 Phase 2: Core Development (Weeks 3-10)

**Duration:** 8 weeks (72 hours total)  
**Goal:** Implement authentication, member management, and statement management

---

### Weeks 3-5: Authentication System (27 hours)

#### Week 3: Firebase Auth Integration (9 hours)

**Monday (1 hour): Firebase Auth Setup**
```javascript
Tasks:
□ Create src/lib/firebase.js
□ Initialize Firebase app
□ Initialize Firebase Auth
□ Export auth instance

File to create: src/lib/firebase.js

Code checkpoint:
import { initializeApp } from 'firebase/app';
import { getAuth } from 'firebase/auth';

const firebaseConfig = { /* your config */ };
const app = initializeApp(firebaseConfig);
export const auth = getAuth(app);
```

**Tuesday (1 hour): Auth Hook - Part 1**
```javascript
Tasks:
□ Create src/hooks/useAuth.js
□ Set up state (user, loading)
□ Implement useEffect with onAuthStateChanged
□ Test that hook works (console.log user)

File to create: src/hooks/useAuth.js
```

**Wednesday (1 hour): Auth Hook - Part 2**
```javascript
Tasks:
□ Implement signUp function
□ Implement signIn function
□ Implement signOut function
□ Add error handling

Complete: src/hooks/useAuth.js
```

**Thursday (1 hour): Login UI - Structure**
```javascript
Tasks:
□ Create src/components/auth/Login.jsx
□ Create basic form structure (email, password inputs)
□ Add submit button
□ Style with Tailwind CSS (basic styling)

File to create: src/components/auth/Login.jsx
```

**Friday (1 hour): Login UI - Functionality**
```javascript
Tasks:
□ Connect form to useAuth hook
□ Handle form submission
□ Add loading state
□ Add error message display

Update: src/components/auth/Login.jsx
```

**Saturday (2 hours): Signup UI & Toggle**
```javascript
Tasks:
□ Add signup mode to Login component
□ Add toggle between login/signup
□ Test signup flow
□ Test login flow
□ Fix any bugs

Update: src/components/auth/Login.jsx
Test: Create account and sign in
```

**Sunday (2 hours): Protected Routes**
```javascript
Tasks:
□ Create src/components/auth/ProtectedRoute.jsx
□ Set up React Router in App.jsx
□ Create routes: /, /dashboard
□ Test that unauthenticated users redirect to login

Files to create/update:
- src/components/auth/ProtectedRoute.jsx
- src/App.jsx (add routing)

Test: Try accessing /dashboard without login
```

**Week 3 Checkpoint:**
- ✅ Can create account
- ✅ Can sign in
- ✅ Can sign out
- ✅ Protected routes working

---

#### Week 4: Dashboard & Navigation (9 hours)

**Monday (1 hour): Header Component**
```javascript
Tasks:
□ Create src/components/layout/Header.jsx
□ Add logo/title
□ Add navigation links (Dashboard, Members)
□ Add sign out button
□ Style with Tailwind

File to create: src/components/layout/Header.jsx
```

**Tuesday (1 hour): Layout Component**
```javascript
Tasks:
□ Create src/components/layout/Layout.jsx
□ Include Header
□ Add main content area
□ Add footer (optional)

File to create: src/components/layout/Layout.jsx
```

**Wednesday (1 hour): Dashboard - Basic Structure**
```javascript
Tasks:
□ Create src/components/dashboard/Dashboard.jsx
□ Add welcome message with user email
□ Add placeholder for stats (member count, statement count)
□ Add "Create Statement" button (not functional yet)

File to create: src/components/dashboard/Dashboard.jsx
```

**Thursday (1 hour): Dashboard - Styling**
```javascript
Tasks:
□ Style dashboard with Tailwind
□ Add cards for stats
□ Make responsive (mobile-first)
□ Test on different screen sizes

Update: src/components/dashboard/Dashboard.jsx
```

**Friday (1 hour): Navigation Testing**
```javascript
Tasks:
□ Test navigation between pages
□ Test sign out from dashboard
□ Fix any routing issues
□ Improve mobile navigation

Test all flows:
- Login → Dashboard → Sign Out
- Login → Dashboard → Members (link ready, page placeholder)
```

**Saturday (2 hours): Firestore Setup**
```javascript
Tasks:
□ Initialize Firestore in firebase.js
□ Create firestore.rules with basic security
□ Deploy rules: firebase deploy --only firestore:rules
□ Test Firestore connection

Update: src/lib/firebase.js
Create: firestore.rules

firestore.rules content:
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

**Sunday (2 hours): Storage Setup & Review**
```javascript
Tasks:
□ Initialize Firebase Storage in firebase.js
□ Create storage.rules with basic security
□ Deploy rules: firebase deploy --only storage
□ Review all code written so far
□ Fix any bugs found

Update: src/lib/firebase.js
Create: storage.rules

storage.rules content:
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /statements/{userId}/{fileName} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

**Week 4 Checkpoint:**
- ✅ Dashboard working
- ✅ Navigation working
- ✅ Firestore configured
- ✅ Storage configured

---

#### Week 5: Testing & Bug Fixes (9 hours)

**Monday (1 hour): Manual Testing - Auth**
```
Tasks:
□ Test signup with various inputs (valid/invalid email, weak password)
□ Test login with correct/incorrect credentials
□ Test sign out
□ Document any bugs found

Create: TESTING.md with test results
```

**Tuesday (1 hour): Fix Auth Bugs**
```
Tasks:
□ Fix bugs found in testing
□ Improve error messages
□ Add better validation

Update: Components as needed
```

**Wednesday (1 hour): Mobile Testing**
```
Tasks:
□ Test entire app on mobile device (or DevTools mobile view)
□ Check login form on small screen
□ Check navigation on mobile
□ Fix any mobile-specific issues

Test on: 375px width (iPhone SE size)
```

**Thursday (1 hour): Improve User Experience**
```
Tasks:
□ Add loading spinner when signing in
□ Improve button hover states
□ Add better feedback messages (toast notifications)

npm install react-hot-toast
Update: Login component
```

**Friday (1 hour): Code Cleanup**
```
Tasks:
□ Remove console.log statements
□ Remove unused imports
□ Format code consistently
□ Add comments to complex logic

Run: ESLint (if configured)
```

**Saturday (2 hours): Documentation**
```
Tasks:
□ Update README.md with setup instructions
□ Document authentication flow
□ Add screenshots to README
□ Create CHANGELOG.md

Update: README.md, create CHANGELOG.md
```

**Sunday (2 hours): Git & Backup**
```
Tasks:
□ Commit all work with good commit messages
□ Push to GitHub
□ Create backup of .env.local (secure location)
□ Tag release: git tag v0.1.0-auth

Commands:
git add .
git commit -m "feat: Complete authentication system"
git push origin main
git tag v0.1.0-auth
git push --tags
```

**Week 5 Checkpoint:**
- ✅ Authentication fully tested
- ✅ Bugs fixed
- ✅ Code documented
- ✅ Backed up to GitHub

**Milestone 1 Complete! 🎉**
- Weeks 3-5 done: Authentication System
- 27 hours invested
- Working login/signup system
- Take a break this weekend - you earned it!

---

### Weeks 6-8: Member Management (27 hours)

#### Week 6: Member Data Structure (9 hours)

**Monday (1 hour): Planning Member Features**
```
Tasks:
□ Review user stories for member management
□ Design component structure on paper
□ List all functions needed (add, edit, delete, list)

Deliverable: Plan documented
```

**Tuesday (1 hour): Firestore Members Hook - Setup**
```javascript
Tasks:
□ Create src/hooks/useMembers.js
□ Set up state (members, loading, error)
□ Create members collection reference
□ Export hook

File to create: src/hooks/useMembers.js

Starting code:
import { useState, useEffect } from 'react';
import { collection, query, where, onSnapshot } from 'firebase/firestore';
import { db } from '../lib/firebase';
import { useAuth } from './useAuth';

export const useMembers = () => {
  const [members, setMembers] = useState([]);
  const [loading, setLoading] = useState(true);
  const { user } = useAuth();
  
  // We'll add more here...
  
  return { members, loading };
};
```

**Wednesday (1 hour): Real-time Listener**
```javascript
Tasks:
□ Implement useEffect with onSnapshot
□ Query members where isActive === true
□ Update state when members change
□ Handle cleanup

Update: src/hooks/useMembers.js

Add to useEffect:
const membersRef = collection(db, 'users', user.uid, 'members');
const q = query(membersRef, where('isActive', '==', true));

const unsubscribe = onSnapshot(q, (snapshot) => {
  const membersList = snapshot.docs.map(doc => ({
    id: doc.id,
    ...doc.data()
  }));
  setMembers(membersList);
  setLoading(false);
});

return unsubscribe;
```

**Thursday (1 hour): Add Member Function**
```javascript
Tasks:
□ Implement addMember function
□ Use addDoc to create member
□ Add isActive: true by default
□ Add createdAt timestamp
□ Handle errors

Update: src/hooks/useMembers.js

import { addDoc, serverTimestamp } from 'firebase/firestore';

const addMember = async (memberData) => {
  try {
    const membersRef = collection(db, 'users', user.uid, 'members');
    await addDoc(membersRef, {
      ...memberData,
      isActive: true,
      createdAt: serverTimestamp()
    });
    return { success: true };
  } catch (error) {
    return { success: false, error: error.message };
  }
};

return { members, loading, addMember };
```

**Friday (1 hour): Update & Delete Functions**
```javascript
Tasks:
□ Implement updateMember function
□ Implement deleteMember function (soft delete)
□ Export all functions

Update: src/hooks/useMembers.js

import { doc, updateDoc } from 'firebase/firestore';

const updateMember = async (memberId, updates) => {
  try {
    const memberRef = doc(db, 'users', user.uid, 'members', memberId);
    await updateDoc(memberRef, {
      ...updates,
      updatedAt: serverTimestamp()
    });
    return { success: true };
  } catch (error) {
    return { success: false, error: error.message };
  }
};

const deleteMember = async (memberId) => {
  try {
    const memberRef = doc(db, 'users', user.uid, 'members', memberId);
    await updateDoc(memberRef, { isActive: false });
    return { success: true };
  } catch (error) {
    return { success: false, error: error.message };
  }
};

return { members, loading, addMember, updateMember, deleteMember };
```

**Saturday (2 hours): Member List Component**
```javascript
Tasks:
□ Create src/components/members/MemberList.jsx
□ Use useMembers hook
□ Display members in a table
□ Add "+ Add Member" button
□ Show loading state
□ Show empty state if no members

File to create: src/components/members/MemberList.jsx

Basic structure:
export const MemberList = () => {
  const { members, loading } = useMembers();
  
  if (loading) return <div>Loading members...</div>;
  
  return (
    <div>
      <h2>Members</h2>
      <button>+ Add Member</button>
      {members.length === 0 ? (
        <p>No members yet. Add your first member!</p>
      ) : (
        <table>
          {/* We'll add table rows here */}
        </table>
      )}
    </div>
  );
};
```

**Sunday (2 hours): Member List Styling**
```javascript
Tasks:
□ Style table with Tailwind CSS
□ Make responsive (stack on mobile)
□ Add edit and delete icons (use lucide-react)
□ Style buttons

Update: src/components/members/MemberList.jsx

npm install lucide-react
import { Edit2, Trash2, Plus } from 'lucide-react';

Make it look good with Tailwind classes!
```

**Week 6 Checkpoint:**
- ✅ useMembers hook complete
- ✅ Can fetch members from Firestore
- ✅ Member list displays
- ✅ Styled and responsive

---

#### Week 7: Member Form (9 hours)

**Monday (1 hour): Form Component Structure**
```javascript
Tasks:
□ Create src/components/members/MemberForm.jsx
□ Create form with name, email, phone inputs
□ Add useState for form data
□ Add basic styling

File to create: src/components/members/MemberForm.jsx

const [formData, setFormData] = useState({
  name: '',
  email: '',
  phone: ''
});
```

**Tuesday (1 hour): Form Validation**
```javascript
Tasks:
□ Add email validation
□ Add required field validation
□ Show validation errors
□ Disable submit if invalid

Update: src/components/members/MemberForm.jsx

Add validation logic:
const validateEmail = (email) => {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
};
```

**Wednesday (1 hour): Add Member Functionality**
```javascript
Tasks:
□ Connect form to useMembers hook
□ Handle form submission
□ Call addMember function
□ Show success message
□ Clear form after submission

Update: src/components/members/MemberForm.jsx

const { addMember } = useMembers();

const handleSubmit = async (e) => {
  e.preventDefault();
  const result = await addMember(formData);
  if (result.success) {
    toast.success('Member added!');
    setFormData({ name: '', email: '', phone: '' });
  }
};
```

**Thursday (1 hour): Integrate Form with List**
```javascript
Tasks:
□ Add form to MemberList component
□ Show/hide form with state
□ "+ Add Member" button shows form
□ "Cancel" button hides form

Update: src/components/members/MemberList.jsx

const [showForm, setShowForm] = useState(false);
```

**Friday (1 hour): Edit Member - Part 1**
```javascript
Tasks:
□ Add editingId state to track which member is being edited
□ Populate form with member data when editing
□ Change form submit to handle both add and edit

Update: src/components/members/MemberForm.jsx and MemberList.jsx

Add prop: editingMember
Prepopulate form if editingMember exists
```

**Saturday (2 hours): Edit Member - Part 2**
```javascript
Tasks:
□ Connect edit to updateMember function
□ Test editing a member
□ Fix any bugs
□ Update success messages

Update: src/components/members/MemberForm.jsx

const handleSubmit = async (e) => {
  e.preventDefault();
  const result = editingId
    ? await updateMember(editingId, formData)
    : await addMember(formData);
  
  if (result.success) {
    toast.success(editingId ? 'Member updated!' : 'Member added!');
    // Clear form and close
  }
};
```

**Sunday (2 hours): Delete Member**
```javascript
Tasks:
□ Add delete confirmation dialog
□ Connect delete button to deleteMember function
□ Test deleting a member
□ Verify member disappears from list

Update: src/components/members/MemberList.jsx

const handleDelete = async (memberId) => {
  if (confirm('Are you sure you want to delete this member?')) {
    const result = await deleteMember(memberId);
    if (result.success) {
      toast.success('Member deleted');
    }
  }
};

Add onClick to delete button
```

**Week 7 Checkpoint:**
- ✅ Can add members
- ✅ Can edit members
- ✅ Can delete members
- ✅ Form validation working

---

#### Week 8: Testing & Polish (9 hours)

**Monday (1 hour): Manual Testing - Members**
```
Tasks:
□ Test adding member with all fields
□ Test adding member without phone (optional field)
□ Test adding member without name (should fail)
□ Test adding member with invalid email (should fail)
□ Test editing member
□ Test deleting member

Document: Any bugs found
```

**Tuesday (1 hour): Fix Bugs**
```
Tasks:
□ Fix any bugs found during testing
□ Improve error messages
□ Add loading states to buttons

Update: Components as needed
```

**Wednesday (1 hour): Real-time Testing**
```
Tasks:
□ Open app in two browser tabs
□ Add member in tab 1
□ Verify it appears in tab 2 immediately (real-time)
□ Edit in tab 1, verify update in tab 2
□ Delete in tab 1, verify disappears in tab 2

If real-time doesn't work, debug onSnapshot
```

**Thursday (1 hour): Improve UX**
```
Tasks:
□ Add better empty state (no members)
□ Add loading spinner when adding/editing
□ Improve button styles and hover states
□ Make mobile experience better

Update: MemberList and MemberForm components
```

**Friday (1 hour): Email Validation Enhancement**
```
Tasks:
□ Check for duplicate emails
□ Show error if email already exists
□ Make check case-insensitive

Update: src/hooks/useMembers.js or form validation
```

**Saturday (2 hours): Edge Case Testing**
```
Tasks:
□ Test with 0 members
□ Test with 1 member
□ Test with 10 members
□ Test with very long names
□ Test with special characters in names
□ Fix any issues found

Document: Test results
```

**Sunday (2 hours): Documentation & Commit**
```
Tasks:
□ Update README with member management info
□ Add comments to code
□ Commit all work to Git
□ Push to GitHub
□ Tag: v0.2.0-members

Commands:
git add .
git commit -m "feat: Complete member management system"
git push origin main
git tag v0.2.0-members
git push --tags
```

**Week 8 Checkpoint:**
- ✅ Member management fully tested
- ✅ Bugs fixed
- ✅ Real-time updates working
- ✅ Code committed

**Milestone 2 Complete! 🎉**
- Weeks 6-8 done: Member Management
- 27 hours invested
- Can manage family members
- Take a breather - great progress!

---

### Weeks 9-10: Statement Management (18 hours)

#### Week 9: Statement Creation (9 hours)

**Monday (1 hour): Plan Statement Features**
```
Tasks:
□ Review statement user stories
□ Design data structure on paper
□ Plan calculation logic
□ Sketch statement form layout

Deliverable: Statement plan documented
```

**Tuesday (1 hour): Calculation Utility**
```javascript
Tasks:
□ Create src/utils/calculations.js
□ Implement calculateMemberBills function
□ Add rounding logic
□ Test with example data

File to create: src/utils/calculations.js

export const calculateMemberBills = (data) => {
  const { totalTax, totalCredits, memberCharges } = data;
  const memberCount = memberCharges.length;
  
  const taxPerMember = totalTax / memberCount;
  const creditPerMember = totalCredits / memberCount;
  
  return memberCharges.map(member => ({
    ...member,
    taxShare: parseFloat(taxPerMember.toFixed(2)),
    creditShare: parseFloat(creditPerMember.toFixed(2)),
    totalAmount: parseFloat((
      member.dataCharges + 
      member.deviceCharges + 
      taxPerMember - 
      creditPerMember
    ).toFixed(2))
  }));
};

Test this with console.log!
```

**Wednesday (1 hour): Test Calculations**
```javascript
Tasks:
□ Create test cases with known answers
□ Verify calculations with calculator
□ Test edge cases (0 tax, 0 credits, 1 member)
□ Fix any issues

Test cases:
Total Tax: $30, Credits: $15, Members: 3
Expected: Each pays $10 tax, gets $5 credit

Member 1: $50 data + $30 device = $80 + $10 - $5 = $85 ✓
Member 2: $45 data + $25 device = $70 + $10 - $5 = $75 ✓
Member 3: $40 data + $35 device = $75 + $10 - $5 = $80 ✓
```

**Thursday (1 hour): Statement Hook - Setup**
```javascript
Tasks:
□ Create src/hooks/useStatements.js
□ Set up state (statements, loading)
□ Create createStatement function skeleton
□ Export hook

File to create: src/hooks/useStatements.js
```

**Friday (1 hour): Statement Hook - Create Function**
```javascript
Tasks:
□ Implement createStatement function
□ Check for duplicate month/year
□ Create statement document
□ Create memberBills documents
□ Use batch writes

Update: src/hooks/useStatements.js

import { collection, addDoc, writeBatch, query, where, getDocs } from 'firebase/firestore';

const createStatement = async (statementData) => {
  // Check for duplicate
  const statementsRef = collection(db, 'users', user.uid, 'statements');
  const q = query(
    statementsRef, 
    where('month', '==', statementData.month),
    where('year', '==', statementData.year)
  );
  const existing = await getDocs(q);
  
  if (!existing.empty) {
    return { success: false, error: 'Statement already exists for this month/year' };
  }
  
  // Create statement and bills...
};
```

**Saturday (2 hours): Statement Form - Structure**
```javascript
Tasks:
□ Create src/components/statements/StatementForm.jsx
□ Add month and year selectors
□ Add total bill, tax, credits inputs
□ Add form styling
□ Make responsive

File to create: src/components/statements/StatementForm.jsx

Structure:
- Month dropdown (Jan-Dec)
- Year dropdown (2020-2030)
- Total Bill input ($)
- Total Tax input ($)
- Total Credits input ($)
```

**Sunday (2 hours): Member Charges Input**
```javascript
Tasks:
□ Create src/components/statements/MemberChargeInput.jsx
□ Display all active members
□ Add data charges input for each member
□ Add device charges input for each member
□ Show calculated totals in real-time

File to create: src/components/statements/MemberChargeInput.jsx

Fetch members with useMembers hook
For each member, show:
- Member name
- Data charges input
- Device charges input
- Calculated total (data + device + tax share - credit share)
```

**Week 9 Checkpoint:**
- ✅ Calculations working correctly
- ✅ Statement form structure created
- ✅ Member charge inputs created
- ✅ Real-time calculation display

---

#### Week 10: Statement History & Integration (9 hours)

**Monday (1 hour): Complete Statement Creation**
```javascript
Tasks:
□ Connect form submit to createStatement
□ Show success message
□ Redirect to dashboard after creation
□ Handle errors

Update: src/components/statements/StatementForm.jsx

const handleSubmit = async (e) => {
  e.preventDefault();
  
  const statementData = {
    month,
    year,
    totalBill,
    totalTax,
    totalCredits,
    memberCharges // array of {memberId, dataCharges, deviceCharges}
  };
  
  const result = await createStatement(statementData);
  
  if (result.success) {
    toast.success('Statement created!');
    navigate('/dashboard');
  } else {
    toast.error(result.error);
  }
};
```

**Tuesday (1 hour): Test Statement Creation**
```
Tasks:
□ Test creating a statement with 2 members
□ Verify calculations are correct
□ Check Firestore console to see documents created
□ Fix any bugs

Test data:
Month: February, Year: 2024
Total Bill: $300, Tax: $30, Credits: $15
Member 1: Data $50, Device $30
Member 2: Data $45, Device $25
```

**Wednesday (1 hour): Statement List Component**
```javascript
Tasks:
□ Create src/components/statements/StatementList.jsx
□ Fetch all statements for user
□ Display in list (newest first)
□ Show month, year, total amount
□ Add click to view details

File to create: src/components/statements/StatementList.jsx

useEffect(() => {
  const statementsRef = collection(db, 'users', user.uid, 'statements');
  const q = query(statementsRef, orderBy('year', 'desc'), orderBy('month', 'desc'));
  
  const unsubscribe = onSnapshot(q, (snapshot) => {
    const statementsList = snapshot.docs.map(doc => ({
      id: doc.id,
      ...doc.data()
    }));
    setStatements(statementsList);
  });
  
  return unsubscribe;
}, [user]);
```

**Thursday (1 hour): Statement Detail View**
```javascript
Tasks:
□ Create src/components/statements/StatementDetail.jsx
□ Display statement totals (bill, tax, credits)
□ Fetch and display all member bills for this statement
□ Style with table

File to create: src/components/statements/StatementDetail.jsx

Fetch memberBills:
const billsRef = collection(db, 'users', user.uid, 'memberBills');
const q = query(billsRef, where('statementId', '==', statementId));

Display in table:
Name | Data | Device | Tax | Credits | Total
```

**Friday (1 hour): Routing & Navigation**
```javascript
Tasks:
□ Add routes in App.jsx:
  - /statements (list)
  - /statements/new (create form)
  - /statements/:id (detail view)
□ Update navigation links
□ Test navigation flow

Update: src/App.jsx

<Route path="/statements" element={<StatementList />} />
<Route path="/statements/new" element={<StatementForm />} />
<Route path="/statements/:id" element={<StatementDetail />} />
```

**Saturday (2 hours): Dashboard Integration**
```javascript
Tasks:
□ Update Dashboard to show:
  - Total member count
  - Total statement count
  - Recent statements (5 most recent)
□ Add "Create New Statement" button
□ Make dashboard look nice

Update: src/components/dashboard/Dashboard.jsx

Fetch counts from Firestore
Display recent statements with link to details
```

**Sunday (2 hours): End-to-End Testing**
```
Tasks:
□ Complete flow test:
  1. Login
  2. Add 3 members
  3. Create statement
  4. Verify calculations
  5. View statement list
  6. View statement detail
  7. Check dashboard shows correct counts
□ Fix any bugs found
□ Test on mobile

Document: Full flow works end-to-end!
```

**Week 10 Checkpoint:**
- ✅ Can create statements
- ✅ Can view statement history
- ✅ Can view statement details
- ✅ Dashboard shows stats
- ✅ Full flow working

**Milestone 3 Complete! 🎉**
- Weeks 9-10 done: Statement Management
- 18 hours invested
- Core app functionality complete
- You're over halfway there! 💪

---

## 📧 Phase 3: Email Integration (Weeks 11-12)

**Duration:** 2 weeks (18 hours total)  
**Goal:** Implement email notifications via SendGrid

---

### Week 11: SendGrid & Cloud Function (9 hours)

**Monday (1 hour): Review SendGrid Setup**
```
Tasks:
□ Login to SendGrid account
□ Verify sender email is still verified
□ Confirm API key is still valid
□ Review SendGrid documentation

Verify: Sender email verified ✓
```

**Tuesday (1 hour): Design Email Template**
```html
Tasks:
□ Create email template in HTML
□ Include member name placeholder
□ Include bill breakdown table
□ Include total amount (highlighted)
□ Test HTML in browser

Create: functions/templates/bill-notification.html

Basic structure:
<!DOCTYPE html>
<html>
<head>
  <style>
    /* Simple, email-safe CSS */
  </style>
</head>
<body>
  <h1>Your Mobile Bill for {{month}} {{year}}</h1>
  <p>Hi {{memberName}},</p>
  <table>
    <tr><td>Data Charges:</td><td>${{dataCharges}}</td></tr>
    <tr><td>Device Charges:</td><td>${{deviceCharges}}</td></tr>
    <tr><td>Tax Share:</td><td>${{taxShare}}</td></tr>
    <tr><td>Credit Share:</td><td>-${{creditShare}}</td></tr>
    <tr><td><strong>Total:</strong></td><td><strong>${{totalAmount}}</strong></td></tr>
  </table>
</body>
</html>
```

**Wednesday (1 hour): Cloud Function Setup**
```bash
Tasks:
□ Navigate to functions folder: cd functions
□ Install SendGrid: npm install @sendgrid/mail
□ Verify functions/package.json updated
□ Configure SendGrid API key

Commands:
cd functions
npm install @sendgrid/mail
firebase functions:config:set sendgrid.api_key="YOUR_API_KEY"
firebase functions:config:set sendgrid.sender="your-verified-email@example.com"
firebase functions:config:get
```

**Thursday (1 hour): Cloud Function - Structure**
```javascript
Tasks:
□ Open functions/index.js
□ Import dependencies
□ Create sendBillNotifications function skeleton
□ Export function

Update: functions/index.js

const functions = require('firebase-functions');
const admin = require('firebase-admin');
const sgMail = require('@sendgrid/mail');

admin.initializeApp();
sgMail.setApiKey(functions.config().sendgrid.api_key);

exports.sendBillNotifications = functions.https.onCall(async (data, context) => {
  // Verify authentication
  if (!context.auth) {
    throw new functions.https.HttpsError('unauthenticated', 'Must be logged in');
  }
  
  // We'll implement this...
});
```

**Friday (1 hour): Cloud Function - Fetch Data**
```javascript
Tasks:
□ Get statementId from data parameter
□ Fetch statement document
□ Fetch all memberBills for this statement
□ Handle errors

Update: functions/index.js

const { statementId } = data;
const userId = context.auth.uid;

try {
  // Fetch statement
  const statementDoc = await admin.firestore()
    .collection('users')
    .doc(userId)
    .collection('statements')
    .doc(statementId)
    .get();
  
  if (!statementDoc.exists) {
    throw new functions.https.HttpsError('not-found', 'Statement not found');
  }
  
  const statement = statementDoc.data();
  
  // Fetch member bills
  const billsSnapshot = await admin.firestore()
    .collection('users')
    .doc(userId)
    .collection('memberBills')
    .where('statementId', '==', statementId)
    .get();
  
  const bills = billsSnapshot.docs.map(doc => ({
    id: doc.id,
    ...doc.data()
  }));
  
  // Continue with email sending...
} catch (error) {
  console.error('Error:', error);
  throw new functions.https.HttpsError('internal', error.message);
}
```

**Saturday (2 hours): Cloud Function - Send Emails**
```javascript
Tasks:
□ Loop through each member bill
□ Generate personalized email for each
□ Send email via SendGrid
□ Collect results

Update: functions/index.js

// For each bill, send email
const emailPromises = bills.map(bill => {
  const msg = {
    to: bill.memberEmail,
    from: functions.config().sendgrid.sender,
    subject: `Your Mobile Bill for ${getMonthName(statement.month)} ${statement.year}`,
    html: generateEmailHTML(bill, statement) // We'll create this function
  };
  
  return sgMail.send(msg);
});

await Promise.all(emailPromises);

// Helper function to get month name
function getMonthName(month) {
  const months = ['January', 'February', 'March', 'April', 'May', 'June',
                  'July', 'August', 'September', 'October', 'November', 'December'];
  return months[month - 1];
}

// Helper function to generate HTML
function generateEmailHTML(bill, statement) {
  // Use template from Tuesday, replace placeholders
  return `
    <!DOCTYPE html>
    <html>
    <body>
      <h1>Your Mobile Bill for ${getMonthName(statement.month)} ${statement.year}</h1>
      <p>Hi ${bill.memberName},</p>
      <table>
        <tr><td>Data Charges:</td><td>$${bill.dataCharges.toFixed(2)}</td></tr>
        <tr><td>Device Charges:</td><td>$${bill.deviceCharges.toFixed(2)}</td></tr>
        <tr><td>Tax Share:</td><td>$${bill.taxShare.toFixed(2)}</td></tr>
        <tr><td>Credit Share:</td><td>-$${bill.creditShare.toFixed(2)}</td></tr>
        <tr><td><strong>Total:</strong></td><td><strong>$${bill.totalAmount.toFixed(2)}</strong></td></tr>
      </table>
    </body>
    </html>
  `;
}
```

**Sunday (2 hours): Cloud Function - Update Status**
```javascript
Tasks:
□ Update memberBills with notificationSent = true
□ Update statement with notificationsSentAt timestamp
□ Use batch writes
□ Deploy function

Update: functions/index.js

// After emails sent successfully
const batch = admin.firestore().batch();

// Update each member bill
bills.forEach(bill => {
  const billRef = admin.firestore()
    .collection('users')
    .doc(userId)
    .collection('memberBills')
    .doc(bill.id);
  
  batch.update(billRef, {
    notificationSent: true,
    notificationSentAt: admin.firestore.FieldValue.serverTimestamp()
  });
});

// Update statement
const statementRef = admin.firestore()
  .collection('users')
  .doc(userId)
  .collection('statements')
  .doc(statementId);

batch.update(statementRef, {
  status: 'sent',
  notificationsSentAt: admin.firestore.FieldValue.serverTimestamp()
});

await batch.commit();

return { success: true, message: `Sent ${bills.length} notifications` };

Deploy:
firebase deploy --only functions
```

**Week 11 Checkpoint:**
- ✅ Email template created
- ✅ Cloud Function written
- ✅ Function deployed
- ✅ Ready to test

---

### Week 12: Frontend Integration & Testing (9 hours)

**Monday (1 hour): Frontend Hook**
```javascript
Tasks:
□ Create src/hooks/useNotifications.js
□ Implement sendNotifications function
□ Call Cloud Function
□ Handle loading/error states

File to create: src/hooks/useNotifications.js

import { httpsCallable } from 'firebase/functions';
import { functions } from '../lib/firebase';

export const useNotifications = () => {
  const sendNotifications = async (statementId) => {
    try {
      const sendBillNotifications = httpsCallable(functions, 'sendBillNotifications');
      const result = await sendBillNotifications({ statementId });
      return { success: true, data: result.data };
    } catch (error) {
      return { success: false, error: error.message };
    }
  };

  return { sendNotifications };
};
```

**Tuesday (1 hour): Add Send Button**
```javascript
Tasks:
□ Update StatementDetail component
□ Add "Send Notifications" button
□ Connect to sendNotifications function
□ Show loading state while sending
□ Show success/error message

Update: src/components/statements/StatementDetail.jsx

const { sendNotifications } = useNotifications();
const [sending, setSending] = useState(false);

const handleSendNotifications = async () => {
  setSending(true);
  const result = await sendNotifications(statementId);
  setSending(false);
  
  if (result.success) {
    toast.success('Notifications sent successfully!');
  } else {
    toast.error('Failed to send notifications');
  }
};

<button onClick={handleSendNotifications} disabled={sending}>
  {sending ? 'Sending...' : 'Send Notifications'}
</button>
```

**Wednesday (1 hour): Test Email Sending**
```
Tasks:
□ Create a test statement
□ Click "Send Notifications" button
□ Check your email inbox
□ Verify email received
□ Check email formatting
□ Check all member emails received

Test checklist:
□ Email arrives (check spam folder too)
□ Subject line correct
□ Member name correct
□ Charges are correct
□ Total is correct
□ Email looks good on mobile
□ Email looks good on desktop
```

**Thursday (1 hour): Fix Email Issues**
```
Tasks:
□ Fix any issues found in testing
□ Improve email template styling
□ Test again
□ Verify fixes work

Common issues:
- Email in spam folder → Add more text content
- Formatting broken → Check HTML/CSS
- Wrong amounts → Check Cloud Function logic
```

**Friday (1 hour): Prevent Duplicate Sends**
```javascript
Tasks:
□ Check if notifications already sent
□ Disable button if already sent
□ Show "Already Sent" message

Update: src/components/statements/StatementDetail.jsx

// Check statement status
const notificationsSent = statement.status === 'sent';

<button 
  onClick={handleSendNotifications} 
  disabled={sending || notificationsSent}
>
  {notificationsSent ? 'Notifications Already Sent' : 
   sending ? 'Sending...' : 
   'Send Notifications'}
</button>
```

**Saturday (2 hours): End-to-End Email Test**
```
Tasks:
□ Full flow test:
  1. Create new statement
  2. Send notifications
  3. Verify all members receive emails
  4. Check Firestore: notificationSent = true
  5. Verify can't send again (button disabled)
  6. Check Firebase Functions logs for any errors

Commands to check logs:
firebase functions:log

Verify in Firebase Console:
- Check memberBills collection: notificationSent = true
- Check statements collection: status = 'sent'
```

**Sunday (2 hours): Documentation & Commit**
```
Tasks:
□ Update README with email feature
□ Document Cloud Function
□ Add comments to email code
□ Commit all work
□ Push to GitHub
□ Tag release

Commands:
git add .
git commit -m "feat: Add email notification system"
git push origin main
git tag v0.3.0-emails
git push --tags

Update README:
- Document SendGrid setup
- Explain how to configure API key
- Show example email
```

**Week 12 Checkpoint:**
- ✅ Emails sending successfully
- ✅ All members receive emails
- ✅ Can't send duplicates
- ✅ Status tracking working

**Milestone 4 Complete! 🎉**
- Weeks 11-12 done: Email Integration
- 18 hours invested
- Full notification system working
- Almost there! One more push!

---

## 🧪 Phase 4: Testing & Polish (Weeks 13-15)

**Duration:** 3 weeks (27 hours total)  
**Goal:** Comprehensive testing, bug fixes, UI polish

---

### Week 13: Comprehensive Testing (9 hours)

**Monday (1 hour): Create Test Plan**
```
Tasks:
□ List all features to test
□ Create test cases for each feature
□ Create spreadsheet to track results

Test Plan Outline:
1. Authentication (8 test cases)
2. Member Management (10 test cases)
3. Statement Management (12 test cases)
4. Email Notifications (6 test cases)
5. Navigation (5 test cases)
6. Responsive Design (6 test cases)

Create: TESTING.md or Google Sheet
```

**Tuesday (1 hour): Authentication Testing**
```
Test Cases:
□ TC-01: Sign up with valid email/password ✓/✗
□ TC-02: Sign up with invalid email ✓/✗
□ TC-03: Sign up with weak password ✓/✗
□ TC-04: Sign in with correct credentials ✓/✗
□ TC-05: Sign in with wrong password ✓/✗
□ TC-06: Sign out ✓/✗
□ TC-07: Protected route redirect ✓/✗
□ TC-08: Stay signed in after refresh ✓/✗

Document: Results and any bugs found
```

**Wednesday (1 hour): Member Management Testing**
```
Test Cases:
□ TC-09: Add member with all fields ✓/✗
□ TC-10: Add member without phone (optional) ✓/✗
□ TC-11: Add member without name (should fail) ✓/✗
□ TC-12: Add member with invalid email (should fail) ✓/✗
□ TC-13: Add member with duplicate email (should fail) ✓/✗
□ TC-14: Edit member information ✓/✗
□ TC-15: Delete member ✓/✗
□ TC-16: Real-time updates (2 tabs) ✓/✗
□ TC-17: Empty state displayed correctly ✓/✗
□ TC-18: Loading state displayed ✓/✗

Document: Results and bugs
```

**Thursday (1 hour): Statement Testing**
```
Test Cases:
□ TC-19: Create statement with valid data ✓/✗
□ TC-20: Create duplicate statement (should fail) ✓/✗
□ TC-21: Calculations are correct ✓/✗
□ TC-22: View statement list ✓/✗
□ TC-23: View statement details ✓/✗
□ TC-24: Statements sorted correctly ✓/✗
□ TC-25: Dashboard shows correct counts ✓/✗
□ TC-26: Create statement with 0 members (should fail) ✓/✗
□ TC-27: Create statement with negative amounts (should fail) ✓/✗
□ TC-28: Statement with 1 member ✓/✗
□ TC-29: Statement with 10 members ✓/✗
□ TC-30: Real-time updates ✓/✗

Verify calculations manually with calculator!
```

**Friday (1 hour): Email Testing**
```
Test Cases:
□ TC-31: Send notifications to all members ✓/✗
□ TC-32: All members receive emails ✓/✗
□ TC-33: Email content is correct ✓/✗
□ TC-34: Cannot send duplicate notifications ✓/✗
□ TC-35: Notification status updates ✓/✗
□ TC-36: Email displays well on mobile ✓/✗

Check:
- Inbox AND spam folder
- Email on phone
- Email on desktop client
```

**Saturday (2 hours): Browser Testing**
```
Test on different browsers:
□ Chrome (latest) - Full test suite
□ Firefox (latest) - Full test suite
□ Safari (latest) - Full test suite  
□ Edge (latest) - Full test suite

Focus on:
- Layout issues
- Form submissions
- Navigation
- Styling differences

Document: Any browser-specific bugs
```

**Sunday (2 hours): Mobile Testing**
```
Test on mobile devices/sizes:
□ iPhone SE (375px width)
□ iPhone 12 (390px width)
□ iPad (768px width)
□ Android phone

Test:
- Login form usable
- Member list responsive
- Statement form works on small screen
- Navigation works
- Buttons are large enough to tap (44x44px min)
- No horizontal scrolling

Use Chrome DevTools Device Mode or actual device
Document: Any mobile issues
```

**Week 13 Checkpoint:**
- ✅ All features tested
- ✅ Bugs documented
- ✅ Tested on multiple browsers
- ✅ Tested on mobile devices

---

### Week 14: Bug Fixes & Improvements (9 hours)

**Monday (1 hour): Prioritize Bugs**
```
Tasks:
□ Review all bugs found in testing
□ Categorize as: Critical, High, Medium, Low
□ Create fix priority list

Priority:
1. Critical bugs (app doesn't work)
2. High bugs (major features broken)
3. Medium bugs (annoying but not blocking)
4. Low bugs (cosmetic issues)

Focus on Critical and High this week
```

**Tuesday (1 hour): Fix Critical Bugs**
```
Tasks:
□ Fix any critical bugs (if found)
□ Test fixes
□ Commit fixes

Example critical bugs:
- Can't create account
- Can't add members
- Calculations wrong
- Can't send emails
```

**Wednesday (1 hour): Fix High Priority Bugs**
```
Tasks:
□ Fix high priority bugs
□ Test fixes
□ Commit fixes

Example high priority bugs:
- Form validation not working
- Real-time updates broken
- Mobile layout broken
- Error messages not clear
```

**Thursday (1 hour): Improve Error Handling**
```
Tasks:
□ Add try-catch to all async functions
□ Show user-friendly error messages
□ Add error logging (console.error)
□ Test error scenarios

Update: All components with error handling
Add: Helpful error messages instead of technical ones

Example:
❌ "Error: Firebase: Error (auth/wrong-password)"
✅ "Incorrect password. Please try again."
```

**Friday (1 hour): Add Loading States**
```
Tasks:
□ Review all buttons and forms
□ Add loading states to all async operations
□ Use loading spinners
□ Disable buttons while loading

Update: Components that need loading states:
- Login form
- Member form
- Statement form
- Send notifications button
```

**Saturday (2 hours): UI Polish**
```
Tasks:
□ Improve button styles
□ Add hover states
□ Improve form styling
□ Better empty states
□ Consistent spacing
□ Better color scheme

Focus on:
- Make buttons more obvious
- Better contrast for readability
- Consistent margins/padding
- Professional look
```

**Sunday (2 hours): Accessibility Improvements**
```
Tasks:
□ Add ARIA labels to buttons
□ Associate labels with form inputs
□ Improve focus indicators
□ Test keyboard navigation
□ Run Lighthouse accessibility audit

Target: Lighthouse Accessibility score > 90

Add:
- aria-label="Sign out"
- htmlFor and id on form labels
- Visible focus outlines
- Alt text on any images
```

**Week 14 Checkpoint:**
- ✅ Critical bugs fixed
- ✅ High priority bugs fixed
- ✅ Loading states added
- ✅ UI polished
- ✅ Accessibility improved

---

### Week 15: Final Polish & Performance (9 hours)

**Monday (1 hour): Performance Testing**
```
Tasks:
□ Run Lighthouse audit
□ Check page load times
□ Check bundle size
□ Identify performance issues

Commands:
npm run build
npm run preview

Then in Chrome DevTools → Lighthouse → Run audit

Target scores:
- Performance: > 90
- Accessibility: > 90
- Best Practices: > 90
- SEO: > 80
```

**Tuesday (1 hour): Performance Optimization**
```
Tasks:
□ Optimize images (if any)
□ Remove unused code
□ Remove console.log statements
□ Check for memory leaks

Update:
- Remove debug console.logs
- Remove commented-out code
- Check for unused imports
```

**Wednesday (1 hour): Final Testing - Happy Path**
```
Complete User Journey Test:
□ Sign up new account
□ Add 3 family members
□ Create statement for current month
□ Verify calculations correct
□ Send notifications
□ Verify emails received
□ View statement history
□ View statement details
□ Sign out
□ Sign back in

Time the entire flow - should take < 5 minutes

Document: Any friction points
```

**Thursday (1 hour): Fix Medium Priority Bugs**
```
Tasks:
□ Fix remaining medium priority bugs
□ Focus on user experience improvements
□ Test fixes

Medium priority examples:
- Toast notifications stay too long
- Form doesn't clear after submit
- Date format inconsistent
- Button text unclear
```

**Friday (1 hour): Code Cleanup**
```
Tasks:
□ Remove all console.log statements
□ Remove commented code
□ Format all files consistently
□ Add missing comments
□ Remove unused imports

Run:
npm run lint (if configured)
Check each file manually if needed
```

**Saturday (2 hours): Documentation Updates**
```
Tasks:
□ Update README.md
  - Add screenshots
  - Update setup instructions
  - Add troubleshooting section
  - Add features list
□ Update CHANGELOG.md
□ Create USER_GUIDE.md
□ Add inline code comments where needed

Make README professional and complete
```

**Sunday (2 hours): Final Preparation**
```
Tasks:
□ Run full test suite one more time
□ Verify all features work
□ Commit all final changes
□ Create backup of entire project
□ Tag as v1.0.0-rc1 (release candidate)

Commands:
git add .
git commit -m "chore: Final polish and cleanup for v1.0.0"
git push origin main
git tag v1.0.0-rc1
git push --tags

Backup: Copy entire folder to external drive or cloud
```

**Week 15 Checkpoint:**
- ✅ Performance optimized
- ✅ All bugs fixed
- ✅ Code cleaned up
- ✅ Documentation complete
- ✅ Ready for deployment!

**Phase 4 Complete! 🎉**
- Weeks 13-15 done: Testing & Polish
- 27 hours invested
- Production-ready application
- One more week to go!

---

## 🚀 Phase 5: Deployment (Week 16)

**Duration:** 1 week (9 hours total)  
**Goal:** Deploy to production and go live!

---

### Week 16: Production Deployment (9 hours)

**Monday (1 hour): Pre-Deployment Checklist**
```
Review Checklist:
□ All tests passing
□ No console errors
□ All features working
□ Firebase security rules deployed
□ Cloud Functions deployed and tested
□ SendGrid API key configured
□ Environment variables set
□ .env.local NOT committed to Git
□ README.md complete
□ Code committed and pushed

Verify everything one more time!
```

**Tuesday (1 hour): Production Build**
```bash
Tasks:
□ Create production build
□ Test production build locally
□ Verify no errors
□ Check bundle size

Commands:
npm run build

# This creates dist/ folder

# Test locally
npm run preview

# Visit http://localhost:4173
# Test the production build thoroughly

Expected output:
dist/index.html                   X kb
dist/assets/index-[hash].js      XXX kb
dist/assets/index-[hash].css     XX kb
```

**Wednesday (1 hour): Deploy to Firebase Hosting**
```bash
Tasks:
□ Verify Firebase CLI logged in
□ Deploy hosting
□ Verify deployment successful
□ Test live URL

Commands:
# Verify login
firebase login

# Deploy hosting
firebase deploy --only hosting

# Output will show:
# ✔  Deploy complete!
# Hosting URL: https://your-project.web.app

Visit the URL and test!
```

**Thursday (1 hour): Smoke Testing in Production**
```
Production Tests:
□ Visit live URL
□ Create new account (use real email)
□ Add 2-3 real family members
□ Create real statement with actual data
□ Send notifications
□ Verify emails received in production
□ Check Firebase Console for any errors
□ Check Functions logs

Important: Use REAL data since this is production!

Commands to check logs:
firebase functions:log --limit 50
```

**Friday (1 hour): Monitor & Fix**
```
Tasks:
□ Check Firebase Console - Usage tab
□ Check Functions execution logs
□ Check SendGrid dashboard
□ Fix any issues found
□ Redeploy if needed

Monitor:
- Function execution count
- Database reads/writes
- Email delivery rate
- Any errors in logs
```

**Saturday (2 hours): Create Production Documentation**
```
Tasks:
□ Create DEPLOYMENT.md with deployment steps
□ Document production URL
□ Document how to check logs
□ Document troubleshooting steps
□ Update README with production info
□ Create USER_GUIDE.md for family members

Files to create:
- DEPLOYMENT.md (how to deploy)
- USER_GUIDE.md (how to use the app)

Update:
- README.md (add production URL)
```

**Sunday (2 hours): Final Release**
```
Tasks:
□ Final test of all features in production
□ Create GitHub release notes
□ Tag as v1.0.0
□ Share with family members!
□ Celebrate! 🎉

Commands:
git tag -a v1.0.0 -m "Release version 1.0.0 - Mobile Bill Splitter"
git push --tags

On GitHub:
- Go to repository
- Click "Releases"
- Click "Create a new release"
- Select tag v1.0.0
- Write release notes
- Publish release

Share your production URL with family!
Explain how to use the app
```

**Week 16 Checkpoint:**
- ✅ Deployed to production
- ✅ Live and working
- ✅ Documentation complete
- ✅ Family members can use it!

---

## 🎉 PROJECT COMPLETE!

**Total Time Invested:** 144 hours over 16 weeks
**Result:** Working production application!

### What You've Accomplished

✅ **Full-Stack Web Application**
- React frontend with modern UI
- Firebase backend (Auth, Firestore, Functions, Storage)
- SendGrid email integration

✅ **Core Features**
- User authentication
- Member management
- Statement creation
- Automated calculations
- Email notifications
- Historical tracking

✅ **Professional Quality**
- Tested on multiple browsers
- Mobile responsive
- Accessible
- Documented
- Deployed to production

✅ **Real-World Skills**
- React development
- Firebase platform
- Cloud Functions
- Database design
- Email APIs
- Deployment
- Testing
- Git/GitHub

---

## 📊 Success Metrics

### Completion Checklist

**Features:**
- ✅ User can create account and sign in
- ✅ User can manage family members
- ✅ User can create monthly statements
- ✅ System calculates bill splits automatically
- ✅ System sends email notifications
- ✅ User can view statement history
- ✅ App works on mobile and desktop

**Quality:**
- ✅ No critical bugs
- ✅ Tested on major browsers
- ✅ Mobile responsive
- ✅ Professional UI
- ✅ Secure (Firebase rules in place)

**Documentation:**
- ✅ README.md complete
- ✅ Code comments added
- ✅ User guide created
- ✅ Deployment guide created

**Deployment:**
- ✅ Deployed to Firebase Hosting
- ✅ Accessible via public URL
- ✅ Monitoring in place

### Key Performance Indicators (Achieved!)

- **Project Duration:** 16 weeks ✅
- **Time Investment:** 144 hours ✅
- **Features Implemented:** 100% ✅
- **Production Ready:** Yes ✅
- **Family Members Can Use It:** Yes ✅

---

## 💡 Tips for Part-Time Development

### Staying Motivated

**1. Celebrate Small Wins**
- Completed authentication? Celebrate! 🎉
- Fixed a tough bug? Celebrate! 🎉
- Statement creation working? Celebrate! 🎉

**2. Track Progress Visually**
- Use GitHub Projects or Trello
- Move tasks from "To Do" to "Done"
- Seeing progress keeps you motivated

**3. Don't Skip Breaks**
- Every 4 weeks, take a weekend off
- Rest prevents burnout
- Come back refreshed

**4. Focus on One Thing at a Time**
- 1 hour = 1 task
- Don't try to do multiple features in one session
- Quality over quantity

### Managing Your Schedule

**Weekday Sessions (1 hour):**
- Best for: Small, focused tasks
- Examples: Fix a bug, add a button, style a component
- Set a timer for 50 minutes coding + 10 minutes break

**Weekend Sessions (2 hours):**
- Best for: Bigger features, testing, debugging
- Examples: Build entire component, test a feature end-to-end
- Take a 5-minute break every 25 minutes (Pomodoro)

**When Life Happens:**
- Missed a day? That's okay!
- Missed a week? Pick up where you left off
- The timeline has buffer built in

**Stay Consistent:**
- 1 hour daily is better than 7 hours on Sunday
- Consistency > Intensity
- Even 30 minutes is progress

### Dealing with Frustration

**When Stuck on a Bug:**
1. Take a 10-minute break
2. Read the error message carefully
3. Google the exact error message
4. Check Firebase/React documentation
5. Ask ChatGPT or Claude for help
6. Sleep on it - come back tomorrow

**When Feeling Overwhelmed:**
1. Review what you've already accomplished
2. Break the current task into smaller steps
3. Focus on just the next small step
4. Remember: you have 16 weeks, not 1 week

**When Losing Motivation:**
1. Imagine your family using the app
2. Show someone your progress (even if incomplete)
3. Read your initial goals
4. Take a week break if needed
5. Remember: finishing is better than perfect

### Learning as You Go

**You Will Learn:**
- React hooks and state management
- Firebase services (Auth, Firestore, Functions)
- Asynchronous JavaScript (async/await, Promises)
- CSS with Tailwind
- Git and version control
- Debugging techniques
- Testing and QA

**Don't Expect to Know Everything:**
- It's okay to copy-paste code at first
- It's okay to use AI assistants
- It's okay to Google everything
- Understanding comes with practice

**Resources When Stuck:**
- [React Documentation](https://react.dev)
- [Firebase Documentation](https://firebase.google.com/docs)
- [Stack Overflow](https://stackoverflow.com)
- [MDN Web Docs](https://developer.mozilla.org)
- ChatGPT / Claude for explanations

---

## 🔄 After Completion

### Version 2.0 Ideas (Future)

**If you want to continue learning:**

1. **PDF Upload (v2.0)**
   - Let users upload bill PDFs
   - Use Claude API to extract data automatically
   - Estimate: 4 weeks

2. **Payment Tracking (v2.1)**
   - Track who has paid
   - Mark statements as "Paid" or "Pending"
   - Send payment reminders
   - Estimate: 2 weeks

3. **SMS Notifications (v2.3)**
   - Send SMS in addition to email
   - Use Twilio API
   - Estimate: 1 week

4. **Mobile App (v3.0)**
   - React Native iOS/Android apps
   - Estimate: 8 weeks

**But First:** Enjoy v1.0! You built something real!

---

## 🙏 Final Words

You're about to embark on a **16-week journey** to build a real, working web application.

**Remember:**
- Progress over perfection
- Consistency over intensity
- Learning over knowing
- Finishing over starting

**You Can Do This!** 💪

Many people talk about building apps. You're actually doing it.

Stick with the plan, **celebrate every win**, and in 16 weeks, you'll have:
- A working production app
- Real full-stack development skills
- Something to show on your resume
- A tool your family actually uses

**Let's build this! 🚀**

---

## 📞 Getting Help

### When You Need Help

**For Code Issues:**
1. Read the error message carefully
2. Google the error message
3. Check official documentation
4. Ask AI assistant (ChatGPT/Claude)
5. Post on Stack Overflow

**For Firebase Issues:**
- [Firebase Documentation](https://firebase.google.com/docs)
- [Firebase Support](https://firebase.google.com/support)

**For This Project:**
- GitHub repository (create Issues)
- Review this SDLC plan
- Check GitHub Wiki documentation

### Support Resources

- **React:** https://react.dev
- **Firebase:** https://firebase.google.com/docs
- **Tailwind CSS:** https://tailwindcss.com/docs
- **SendGrid:** https://docs.sendgrid.com
- **MDN Web Docs:** https://developer.mozilla.org

---

## 📝 Progress Tracking

### Recommended Tools

**Option 1: GitHub Projects**
- Create project board
- Add cards for each week
- Move to "Done" as you complete

**Option 2: Trello**
- Create board with lists: To Do, In Progress, Done
- Add card for each week
- Satisfying to move cards!

**Option 3: Simple Checklist**
- Print this SDLC plan
- Check off each week as you complete
- Physical checking is motivating!

### Weekly Review Questions

**Every Sunday, ask yourself:**
1. What did I accomplish this week?
2. What challenged me?
3. What did I learn?
4. Am I on track? (It's okay if not!)
5. What's my focus for next week?

Write answers in a journal - you'll love reading this after finishing!

---

## 🎯 Milestones

| Week | Milestone | Reward Yourself! |
|------|-----------|------------------|
| 2 | Environment Setup Complete | 🍕 Pizza night |
| 5 | Authentication Working | 🎮 Play your favorite game |
| 8 | Member Management Done | 🎬 Movie night |
| 10 | Statements Working | 🍽️ Nice dinner out |
| 12 | Emails Sending | 🎉 Party with friends |
| 15 | App Polished | 🏖️ Weekend trip |
| 16 | **DEPLOYED TO PRODUCTION** | 🏆 **YOU'RE A DEVELOPER!** |

---

**Good luck, and enjoy the journey! You've got this! 🚀**

[← Back to Home](Home)