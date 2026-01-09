# User-Login and Connect-with-Laravel
```
import axios from 'axios';
import React, { useState } from 'react';
import { FiMail, FiLock, FiEye, FiEyeOff, FiArrowRight } from 'react-icons/fi';
import { useNavigate } from 'react-router';
```
```
const AdminLogin = () => {
  const [showPassword, setShowPassword] = useState(false);
  const [error, setError] = useState("")
  const [loading, setLoading] = useState(false)
  const navigate = useNavigate()
  const handleLogin = async (e)=>{
    
    e.preventDefault()
    setError("");
    setLoading(true)
    const form = e.target 
    const email = form.email.value 
    const password = form.password.value 
    
    try {
      const response = await axios.post("http://127.0.0.1:8000/api/login",
        {
          email:email,
          password:password
        })

        //Token Save
        localStorage.setItem("token", response.data.token)
        localStorage.setItem("user", JSON.stringify(response.data.user))

        //Redirect to Dashboard
       navigate("/")

      alert("Login successful");
    }catch{
      setError("Invalid email and password")
    }finally{
      setLoading(false)
    }
  }

  return (
    <div onSubmit={handleLogin} className="min-h-screen bg-[#F8FAFC] flex items-center justify-center p-6 relative overflow-hidden">
      
      {/* Background Decorative Blobs */}
      <div className="absolute top-[-10%] left-[-10%] w-96 h-96 bg-red-100/50 rounded-full blur-[100px] animate-pulse"></div>
      <div className="absolute bottom-[-10%] right-[-10%] w-96 h-96 bg-blue-100/40 rounded-full blur-[100px]"></div>

      <div className="w-full max-w-[450px] relative">
        {/* Logo Section */}
        <div className="text-center mb-10">
          {/* <div className="inline-block p-4 bg-white rounded-[2rem] shadow-sm mb-6 border border-slate-50">
             <h1 className="text-2xl font-black text-slate-900 tracking-tighter uppercase">
                
             </h1>
          </div> */}
          <h2 className="text-3xl font-black text-slate-800 tracking-tight">Welcome Back</h2>
          <p className="text-slate-400 text-sm font-bold mt-2 uppercase tracking-widest">Admin Gateway</p>
        </div>

        {/* Login Card */}
        <div className="bg-white/80 backdrop-blur-xl rounded-[2.5rem] p-10 shadow-[0_20px_60px_-15px_rgba(0,0,0,0.05)] border border-white/20">
            {error && <p style={{ color: "red" }}>{error}</p>}
          <form className="space-y-6">
            
            {/* Email Field */}
            <div className="space-y-2">
              <label className="text-[11px] font-black text-slate-400 uppercase tracking-[0.2em] ml-2">Email Address</label>
              <div className="relative group">
                <FiMail className="absolute left-5 top-1/2 -translate-y-1/2 text-slate-300 group-focus-within:text-red-500 transition-colors" size={18} />
                <input 
                  type="email" 
                  name = "email"
                  placeholder="admin@twoinsoft.com" 
                  className="w-full pl-14 pr-6 py-4 bg-slate-50/50 border border-transparent rounded-2xl focus:bg-white focus:border-red-500/20 focus:ring-4 focus:ring-red-500/5 transition-all outline-none text-sm font-bold text-slate-700"
                />
              </div>
            </div>

            {/* Password Field */}
            <div className="space-y-2">
              <div className="flex justify-between items-center ml-2">
                <label className="text-[11px] font-black text-slate-400 uppercase tracking-[0.2em]">Password</label>
                <a href="#" className="text-[10px] font-black text-red-600 uppercase tracking-tighter hover:underline">Forgot?</a>
              </div>
              <div className="relative group">
                <FiLock className="absolute left-5 top-1/2 -translate-y-1/2 text-slate-300 group-focus-within:text-red-500 transition-colors" size={18} />
                <input 
                  type={showPassword ? "text" : "password"} 
                  placeholder="••••••••" 
                  name="password"
                  className="w-full pl-14 pr-14 py-4 bg-slate-50/50 border border-transparent rounded-2xl focus:bg-white focus:border-red-500/20 focus:ring-4 focus:ring-red-500/5 transition-all outline-none text-sm font-bold text-slate-700"
                />
                <button 
                  type="button"
                  onClick={() => setShowPassword(!showPassword)}
                  className="absolute right-5 top-1/2 -translate-y-1/2 text-slate-300 hover:text-slate-600 transition-colors"
                >
                  {showPassword ? <FiEyeOff size={18} /> : <FiEye size={18} />}
                </button>
              </div>
            </div>

            {/* Remember Me */}
            <div className="flex items-center gap-2 ml-1">
               <input type="checkbox" className="w-4 h-4 rounded border-slate-200 text-red-600 focus:ring-red-500 cursor-pointer" id="remember" />
               <label htmlFor="remember" className="text-xs font-bold text-slate-500 cursor-pointer">Keep me logged in</label>
            </div>

            {/* Submit Button */}
            <button type='submit' disabled={loading} className="w-full py-5 bg-slate-900 text-white font-black rounded-2xl hover:bg-red-600 transform active:scale-[0.98] transition-all duration-300 shadow-xl shadow-slate-200 hover:shadow-red-200 uppercase tracking-[0.2em]  ">
              {
                loading ? 
                  <span className="loading loading-bars loading-md"></span> :
                  <span className='flex items-center justify-center gap-3 group'><input type="submit" className='text-[11px]' value="Secure Login" />
                  <FiArrowRight className="group-hover:translate-x-1 transition-transform" /></span>
              }
              
            </button>
          </form>
        </div>

        {/* Bottom Footer */}
        <p className="text-center mt-10 text-xs font-bold text-slate-400 uppercase tracking-tighter">
          Protected by <span className="text-slate-900">Twoinsoft Security</span>
        </p>
      </div>
    </div>
  );

```
};

export default AdminLogin;
