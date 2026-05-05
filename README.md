import { Card, CardContent } from "@/components/ui/card"; import { Button } from "@/components/ui/button"; import { Phone, MapPin, Laptop, Smartphone, Wrench } from "lucide-react"; import { motion } from "framer-motion";

export default function ARMobileCenterWebsite() { return ( <div className="min-h-screen bg-gradient-to-br from-slate-950 via-slate-900 to-black text-white font-sans"> <header className="bg-black border-b border-yellow-500 text-white p-10 text-center shadow-xl"> <motion.h1 initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }} className="text-5xl font-bold" > AR Mobile Center & Computer Zone </motion.h1> <p className="mt-3 text-xl text-slate-300">Luxury Mobile, Computer & iPhone Wholesale Solutions</p> </header>

<section className="max-w-6xl mx-auto px-6 py-16 text-center">
    <h2 className="text-4xl font-bold mb-4 text-yellow-400">Premium Tech Repair & Wholesale Hub</h2>
    <p className="text-lg text-slate-600 max-w-3xl mx-auto">
      We provide professional mobile repairing, laptop/computer services, hardware & software solutions,
      iPhone wholesale deals, accessories, and graphic design services in Lahore.
    </p>
    <div className="mt-6 flex justify-center gap-4">
      <Button size="lg" className="bg-yellow-500 text-black hover:bg-yellow-400">Call Now</Button>
      <Button variant="outline" size="lg" className="border-yellow-500 text-yellow-400">WhatsApp</Button>
    </div>
  </section>

  <section className="max-w-6xl mx-auto px-6 py-8 grid md:grid-cols-3 gap-6">
    <Card className="rounded-2xl shadow-2xl border border-yellow-500/30 bg-slate-900">
      <CardContent className="p-6 text-center">
        <Smartphone className="mx-auto mb-3" size={40} />
        <h3 className="text-xl font-semibold">Mobile Repairing</h3>
        <p className="text-slate-600 mt-2">All brands mobile repairing, software flashing, unlocking & hardware fixing.</p>
      </CardContent>
    </Card>

    <Card className="rounded-2xl shadow-2xl border border-yellow-500/30 bg-slate-900">
      <CardContent className="p-6 text-center">
        <Laptop className="mx-auto mb-3" size={40} />
        <h3 className="text-xl font-semibold">Computer & Laptop Repair</h3>
        <p className="text-slate-600 mt-2">Professional repair services for desktops, laptops, accessories and upgrades.</p>
      </CardContent>
    </Card>

    <Card className="rounded-2xl shadow-2xl border border-yellow-500/30 bg-slate-900">
      <CardContent className="p-6 text-center">
        <Wrench className="mx-auto mb-3" size={40} />
        <h3 className="text-xl font-semibold">Hardware & Software</h3>
        <p className="text-slate-600 mt-2">Windows installation, data backup, software setup, and hardware solutions.</p>
      </CardContent>
    </Card>
  </section>

  <section className="max-w-6xl mx-auto px-6 py-12">
    <h2 className="text-3xl font-bold text-center text-yellow-400 mb-8">Customer Testimonials</h2>
    <div className="grid md:grid-cols-3 gap-6">
      <Card className="rounded-2xl shadow-2xl border border-yellow-500/30 bg-slate-900"><CardContent className="p-6"><p>“Excellent mobile repair service and fast delivery. Highly recommended!”</p><p className="mt-4 text-yellow-400">- Ali Raza</p></CardContent></Card>
      <Card className="rounded-2xl shadow-2xl border border-yellow-500/30 bg-slate-900"><CardContent className="p-6"><p>“Best place for laptop repair and accessories in Lahore.”</p><p className="mt-4 text-yellow-400">- Hamza Khan</p></CardContent></Card>
      <Card className="rounded-2xl shadow-2xl border border-yellow-500/30 bg-slate-900"><CardContent className="p-6"><p>“Trusted iPhone wholesale dealer with great prices.”</p><p className="mt-4 text-yellow-400">- Usman Jutt</p></CardContent></Card>
    </div>
  </section>

  <section className="max-w-5xl mx-auto px-6 py-12">
    <h2 className="text-3xl font-bold text-center text-yellow-400 mb-8">Repair Booking Form</h2>
    <div className="bg-slate-900 border border-yellow-500/30 rounded-2xl shadow-2xl p-8 space-y-4">
      <input className="w-full p-3 rounded-lg bg-slate-800 text-white" placeholder="Your Name" />
      <input className="w-full p-3 rounded-lg bg-slate-800 text-white" placeholder="Phone Number" />
      <textarea className="w-full p-3 rounded-lg bg-slate-800 text-white" placeholder="Describe Your Issue"></textarea>
      <Button className="bg-yellow-500 text-black hover:bg-yellow-400 w-full">Submit Booking</Button>
    </div>
  </section>

  <section className="bg-white shadow-inner mt-10 py-12">
    <div className="max-w-5xl mx-auto px-6 grid md:grid-cols-2 gap-8">
      <div>
        <h2 className="text-3xl font-bold mb-4">Contact Us</h2>
        <p className="flex items-center gap-2 mb-3"><Phone size={18}/> Danish Sandhu: 0317-4851408</p>
        <p className="flex items-center gap-2 mb-3"><Phone size={18}/> Daim Sandhu Jutt: 0323-4752150</p>
        <p className="flex items-start gap-2"><MapPin size={18}/> Manawala near DHA Phase 8, Bedia Road, DHA Lahore, Pakistan</p>
      </div>
      <div className="bg-slate-200 rounded-2xl p-8 flex items-center justify-center">
        <p className="text-slate-600">Luxury Store Location & Google Maps Integration</p>
      </div>
    </div>
  </section>

  <footer className="bg-slate-900 text-white text-center p-6 mt-12">
    <p>© 2026 AR Mobile Center & Computer Zone | Premium Business Website</p>
          <div className="mt-6 space-y-2">
      <p><strong>WhatsApp:</strong> 03174851408</p>
      <p><strong>Facebook:</strong> Danish Sandhu jutt</p>
      <p><strong>YouTube:</strong> Danish Sandhu Official</p>
      <p><strong>TikTok:</strong> Danish Sandhu 1</p>
    </div>
  </footer>
</div>

); }
