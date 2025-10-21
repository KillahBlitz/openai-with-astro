<script>
    import Loader from "./Loader.svelte";
    let prompt = '';
    let result = '';
    let load = false;

    const OPENAI_URL = "https://api.openai.com/v1/chat/completions";
    const OPENAI_API_KEY = import.meta.env.PUBLIC_OPENAI_API_KEY;
    
    const apiSubmit = async () => {
        if (!OPENAI_API_KEY) {
            alert('API Key no encontrada. Verifica tu archivo .env');
            return;
        }
        
        if (!prompt.trim()) {
            alert('Por favor, escribe una pregunta');
            return;
        }
        
        load = true;
        result = '';
        
        try {
            const body = {
                model: "gpt-3.5-turbo",
                messages: [
                    {
                        role: "user",
                        content: prompt
                    }
                ],
                max_tokens: 1024,
                temperature: 0.7
            };

            const response = await fetch(OPENAI_URL, {
                method: "POST",
                headers: {
                    "Content-Type": "application/json",
                    "Authorization": `Bearer ${OPENAI_API_KEY}`
                },
                body: JSON.stringify(body)
            });
            
            if (!response.ok) {
                const errorData = await response.json();
                console.error('API Error:', errorData);
                
                let errorMessage = 'Error desconocido';
                if (errorData.error?.message) {
                    const message = errorData.error.message;
                    if (message.includes('billing') || message.includes('limit')) {
                        errorMessage = 'Sin créditos disponibles. Revisa tu cuenta de OpenAI y añade fondos.';
                    } else if (message.includes('quota')) {
                        errorMessage = 'Cuota excedida. Espera o aumenta tu límite en OpenAI.';
                    } else {
                        errorMessage = message;
                    }
                } else if (response.status === 401) {
                    errorMessage = 'API Key inválida o expirada';
                } else if (response.status === 404) {
                    errorMessage = 'Endpoint no encontrado - verifica la URL de la API';
                } else if (response.status === 400) {
                    errorMessage = 'Solicitud inválida - verifica los parámetros';
                }
                
                throw new Error(errorMessage);
            }
            
            const data = await response.json();
            
            if (data.choices && data.choices[0] && data.choices[0].message) {
                result = data.choices[0].message.content;
                prompt = '';
            } else {
                throw new Error('No se pudo obtener respuesta del chatbot');
            }
        } catch (error) {
            console.error('Error:', error);
            alert(`Error al obtener respuesta: ${error.message}`);
        } finally {
            load = false;
        }
    };
</script>



<div class="max-w mx-auto bg-white rounded-xl shadow-md overflow-hidden">
  <div class="px-4 py-5 sm:px-6">
    <h2 class="text-6xl font-medium text-gray-900">ChatBot GPT</h2>
  </div>
  <div class="border-t border-gray-200">
    <div class="px-4 py-5 sm:p-6">
      <div class="mb-4">
        <textarea
            bind:value={prompt}
            class="border-2 border-pink-500 rounded-md w-full py-2 px-3"
            rows="4"
            placeholder="Escribe tu pregunta aquí..."
        ></textarea>
      </div>
      <div class="mb-4">
        <button 
          class="px-4 py-2 text-white bg-pink-500 rounded-md hover:bg-pink-600 focus:outline-none disabled:opacity-50 disabled:cursor-not-allowed" 
          on:click={apiSubmit}
          disabled={load}
        >
          {load ? 'Generando...' : 'Enviar'}
        </button>
      </div>
      
      {#if result}
        <div class="mt-4 p-4 bg-gray-50 rounded-md border">
          <h3 class="font-semibold text-gray-800 mb-2">Respuesta:</h3>
          <p class="text-gray-700 whitespace-pre-wrap">{result}</p>
        </div>
      {/if}
      
    {#if load}
      <Loader />
    {/if}
    </div>
  </div>
</div>
