export default function BeautyWebsite() {
  return (
    <div className="min-h-screen bg-gradient-to-b from-pink-100 to-white text-gray-800 p-6">
      <div className="max-w-4xl mx-auto">
        <header className="text-center py-16">
          <h1 className="text-5xl font-bold mb-4">O Quanto Ela é Linda</h1>
          <p className="text-lg text-gray-600">
            Um site feito para mostrar o quanto ela consegue ser linda em cada detalhe.
          </p>
        </header>

        <section className="grid md:grid-cols-2 gap-6 mb-10">
          <div className="bg-white rounded-3xl shadow-lg p-6">
            <h2 className="text-2xl font-semibold mb-3">O Sorriso</h2>
            <p>
              O sorriso dela parece iluminar tudo ao redor. É impossível não reparar na felicidade que ela transmite quando sorri.
            </p>
          </div>

          <div className="bg-white rounded-3xl shadow-lg p-6">
            <h2 className="text-2xl font-semibold mb-3">O Jeito Dela</h2>
            <p>
              Ela consegue chamar atenção sem precisar tentar. O jeito dela, a voz, as risadas e até os pequenos detalhes fazem ela parecer única.
            </p>
          </div>
        </section>

        <section className="bg-white rounded-3xl shadow-lg p-8 mb-10">
          <h2 className="text-3xl font-bold mb-4 text-center">Ela Parece Irreal</h2>
          <p className="text-lg leading-8 text-center">
            Ela é o tipo de pessoa que faz qualquer lugar parecer mais bonito só por estar presente. O olhar dela, o sorriso e a energia que transmite fazem dela alguém impossível de esquecer.
          </p>
        </section>

        <section className="grid md:grid-cols-3 gap-6 mb-10">
          <div className="bg-pink-50 rounded-2xl p-5 shadow-md">
            <h3 className="font-bold text-xl mb-2">Olhar</h3>
            <p>O olhar dela consegue prender a atenção de qualquer pessoa em segundos.</p>
          </div>

          <div className="bg-pink-50 rounded-2xl p-5 shadow-md">
            <h3 className="font-bold text-xl mb-2">Personalidade</h3>
            <p>Além de linda, ela tem uma personalidade que deixa tudo ainda mais perfeito.</p>
          </div>

          <div className="bg-pink-50 rounded-2xl p-5 shadow-md">
            <h3 className="font-bold text-xl mb-2">Energia</h3>
            <p>A energia dela consegue deixar qualquer momento mais leve e especial.</p>
          </div>
        </section>

        <footer className="text-center py-8 text-gray-500">
          Feito para a garota mais linda de todas. ✨
        </footer>
      </div>
    </div>
  );
}
