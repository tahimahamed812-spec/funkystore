import React, { useState } from "react";
import { ShoppingCart, Menu, X } from "lucide-react";

export default function FunkyStore() {
  const [cart, setCart] = useState([]);
  const [menuOpen, setMenuOpen] = useState(false);
  const [selectedCategory, setSelectedCategory] = useState("All");

  const products = [
    {
      id: 1,
      name: "Oversized Funky Tee",
      price: 39,
      category: "T-Shirts",
      image:
        "https://images.unsplash.com/photo-1520975922323-9d88f7f6b7c4",
    },
    {
      id: 2,
      name: "Urban Cargo Pants",
      price: 89,
      category: "Pants",
      image:
        "https://images.unsplash.com/photo-1618354691373-d851c5c3a990",
    },
    {
      id: 3,
      name: "Street Hoodie",
      price: 79,
      category: "Hoodies",
      image:
        "https://images.unsplash.com/photo-1602810318383-e386cc2a3ccf",
    },
    {
      id: 4,
      name: "Funky Denim Jacket",
      price: 129,
      category: "Jackets",
      image:
        "https://images.unsplash.com/photo-1541099649105-f69ad21f3246",
    },
  ];

  const categories = ["All", "T-Shirts", "Pants", "Hoodies", "Jackets"];

  const addToCart = (product) => {
    setCart([...cart, product]);
  };

  const filteredProducts =
    selectedCategory === "All"
      ? products
      : products.filter((p) => p.category === selectedCategory);

  return (
    <div className="bg-neutral-100 text-black min-h-screen">
      
      {/* NAVBAR */}
      <nav className="flex justify-between items-center px-4 py-4 bg-white shadow-md sticky top-0 z-50">
        <h1 className="text-2xl font-bold tracking-widest">FUNKY</h1>

        <div className="hidden md:flex gap-4 font-medium">
          {categories.map((cat) => (
            <button
              key={cat}
              onClick={() => setSelectedCategory(cat)}
              className="hover:text-orange-500 transition"
            >
              {cat}
            </button>
          ))}
        </div>

        <div className="flex items-center gap-4">
          <div className="relative">
            <ShoppingCart className="w-6 h-6" />
            {cart.length > 0 && (
              <span className="absolute -top-2 -right-2 bg-orange-500 text-white text-xs px-2 rounded-full">
                {cart.length}
              </span>
            )}
          </div>

          <button
            className="md:hidden"
            onClick={() => setMenuOpen(!menuOpen)}
          >
            {menuOpen ? <X className="w-6 h-6" /> : <Menu className="w-6 h-6" />}
          </button>
        </div>
      </nav>

      {/* MOBILE MENU */}
      {menuOpen && (
        <div className="md:hidden bg-white px-4 py-4 space-y-3 shadow-md">
          {categories.map((cat) => (
            <button
              key={cat}
              onClick={() => {
                setSelectedCategory(cat);
                setMenuOpen(false);
              }}
              className="block w-full text-left py-2 hover:text-orange-500 transition text-lg"
            >
              {cat}
            </button>
          ))}
        </div>
      )}

      {/* HERO SECTION */}
      <section className="h-[70vh] flex flex-col justify-center items-center text-center bg-gradient-to-r from-black to-gray-800 text-white px-4">
        <h2 className="text-4xl md:text-5xl font-extrabold mb-4 md:mb-6">
          OWN THE STREET
        </h2>
        <p className="mb-4 md:mb-6 text-base md:text-lg tracking-wide">
          Wear the attitude. Be unapologetic.
        </p>
        <button
          onClick={() => setSelectedCategory("All")}
          className="bg-orange-500 px-6 py-3 rounded-full font-semibold hover:bg-orange-600 transition"
        >
          SHOP NOW
        </button>
      </section>

      {/* PRODUCTS */}
      <section className="px-4 py-12">
        <h3 className="text-2xl md:text-3xl font-bold mb-8 text-center">
          {selectedCategory}
        </h3>

        <div className="grid grid-cols-1 sm:grid-cols-2 gap-6 md:gap-8">
          {filteredProducts.map((product) => (
            <div
              key={product.id}
              className="bg-white rounded-2xl shadow-lg overflow-hidden hover:scale-105 transition duration-300"
            >
              <img
                src={product.image}
                alt={product.name}
                className="h-64 w-full object-cover"
              />

              <div className="p-4">
                <h4 className="font-semibold text-lg">{product.name}</h4>
                <p className="text-gray-600 mt-2">${product.price}</p>
                <button
                  onClick={() => addToCart(product)}
                  className="mt-4 w-full bg-black text-white py-2 rounded-full hover:bg-orange-500 transition"
                >
                  Add to Cart
                </button>
              </div>
            </div>
          ))}
        </div>
      </section>

      {/* NEWSLETTER */}
      <section className="bg-black text-white py-12 text-center px-4">
        <h3 className="text-2xl md:text-3xl font-bold mb-3">
          Join The Funky Movement
        </h3>
        <p className="mb-4 text-sm md:text-base">
          Get updates about new drops & exclusive deals.
        </p>
        <div className="flex flex-col sm:flex-row justify-center gap-3">
          <input
            type="email"
            placeholder="Enter your email"
            className="px-4 py-3 rounded-full text-black w-full sm:w-64"
          />
          <button className="bg-orange-500 px-6 py-3 rounded-full hover:bg-orange-600 transition w-full sm:w-auto">
            Subscribe
          </button>
        </div>
      </section>

      {/* FOOTER */}
      <footer className="bg-neutral-200 py-6 text-center text-sm px-4">
        © 2026 FUNKY. All Rights Reserved.
      </footer>
    </div>
  );
}# funkystore
