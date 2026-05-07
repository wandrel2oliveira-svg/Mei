export default function Emily15Anos() { return ( <div className="min-h-screen bg-pink-50 flex items-center justify-center p-4"> <div className="w-full max-w-md bg-pink-100 rounded-[30px] shadow-2xl overflow-hidden border border-pink-200"> {/* Topo */} <div className="relative text-center px-6 pt-10 pb-6"> <div className="absolute top-0 left-0 text-pink-300 text-6xl opacity-40">✿</div> <div className="absolute top-4 right-3 text-green-300 text-4xl opacity-70">❀</div>

<h1 className="text-6xl font-bold text-fuchsia-800" style={{ fontFamily: 'cursive' }}>
        Emily
      </h1>

      <div className="flex items-center justify-center gap-3 mt-2">
        <span className="text-4xl font-bold text-pink-500">15</span>
        <span className="text-3xl text-fuchsia-700" style={{ fontFamily: 'cursive' }}>
          anos
        </span>
      </div>

      <p className="text-fuchsia-700 mt-5 text-lg leading-relaxed">
        Neste dia especial, sua presença é mais que importante!
      </p>
    </div>

    {/* Data */}
    <div className="mx-5 bg-white rounded-3xl border-2 border-pink-300 py-5 px-4 shadow-md">
      <div className="grid grid-cols-3 items-center text-center gap-2">
        <div>
          <p className="text-fuchsia-800 font-bold text-xl">SÁBADO</p>
          <p className="text-pink-500 font-semibold">19h30</p>
        </div>

        <div>
          <div className="w-24 h-24 rounded-full border-4 border-pink-300 flex items-center justify-center mx-auto bg-pink-50 shadow-lg">
            <span className="text-5xl font-bold text-fuchsia-800">14</span>
          </div>
        </div>

        <div>
          <p className="text-fuchsia-800 font-bold text-xl">NOVEMBRO</p>
          <p className="text-pink-500 font-semibold">2026</p>
        </div>
      </div>
    </div>

    {/* Endereço */}
    <div className="text-center px-6 py-6">
      <p className="text-fuchsia-700 text-lg font-medium">
        Rua Alegre, 123 - Cidade Brasileira
      </p>
    </div>

    {/* Botões */}
    <div className="grid grid-cols-3 gap-4 px-5 pb-8">
      <a
        href="https://maps.google.com"
        target="_blank"
        className="bg-fuchsia-700 text-white rounded-3xl p-4 flex flex-col items-center justify-center shadow-lg hover:scale-105 transition"
      >
        <span className="text-4xl">📍</span>
        <span className="text-center text-sm mt-2 font-semibold">
          ENDEREÇO NO MAPA
        </span>
      </a>

      <a
        href="https://wa.me/5500000000000"
        target="_blank"
        className="bg-fuchsia-700 text-white rounded-3xl p-4 flex flex-col items-center justify-center shadow-lg hover:scale-105 transition"
      >
        <span className="text-4xl">💖</span>
        <span className="text-center text-sm mt-2 font-semibold">
          CONFIRMAR PRESENÇA
        </span>
      </a>

      <button
        onClick={() => alert(`🎁 Sugestão de presentes!\n\n1. Carro de mais ou menos R$ 6M\n2. Uma casa de R$ 6B\n3. Uma casa para minha mãe e meu pai\n4. Um iPhone 17 Pro Max\n5. Uma pulseira da Gucci\n6. Viagem para Disney\n7. Uma smart TV de 200 polegadas`) }
        className="bg-fuchsia-700 text-white rounded-3xl p-4 flex flex-col items-center justify-center shadow-lg hover:scale-105 transition"
      >
        <span className="text-4xl">🎁</span>
        <span className="text-center text-sm mt-2 font-semibold">
          SUGESTÃO DE PRESENTE
        </span>
      </button>
    </div>

    {/* Rodapé */}
    <div className="pb-8 text-center px-4">
      <p className="text-fuchsia-700 underline font-semibold text-lg">
        Clique nos ícones para interagir.
      </p>
    </div>
  </div>
</div>

); }
