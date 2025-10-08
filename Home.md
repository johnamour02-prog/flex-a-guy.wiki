*Models:*
- `User.js` – name, email, balance
- `TopUpRequest.js` – userId, amount, status
- `WithdrawalRequest.js` – userId, amount, status

*Routes:*
- `/api/users` → GET, POST, PUT, DELETE
- `/api/topups` → GET, POST, PUT
- `/api/withdrawals` → GET, POST, PUT

---

2. *Frontend (React)*

*Admin Components:*
- `AdminDashboard.jsx` – summary stats
- `UserList.jsx` – view/add/edit/delete users
- `TopUpRequests.jsx` – view/approve/reject top-ups
- `WithdrawalPanel.jsx` – manage withdrawals

---

3. *Navigation (React Router)*

Set up your `App.js` like this:

```jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import AdminDashboard from './pages/AdminDashboard';
import UserList from './pages/UserList';
import TopUpRequests from './pages/TopUpRequests';
import WithdrawalPanel from './pages/WithdrawalPanel';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/admin/dashboard" element={<AdminDashboard />} />
        <Route path="/admin/users" element={<UserList />} />