# Todo Frontend (Redesign)

## 1) Configure backend URL
Copy `.env.example` to `.env` and set:
```
VITE_API_URL=http://localhost:4000/api
```

## 2) Run
```
npm i
npm run dev
```

## Notes
- Token is stored in `localStorage` as `token`.
- Backend must allow CORS from `http://localhost:5173`.
