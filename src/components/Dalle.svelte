<script>
    import Loader from "./Loader.svelte";
    let prompt = '';
    let url = '';
    let load = false;

    const OPENAI_URL = "https://api.openai.com/v1/images/generations";
    const OPENAI_API_KEY = import.meta.env.PUBLIC_OPENAI_API_KEY;
    
    const apiSubmit = async () => {
        if (!OPENAI_API_KEY) {
            alert('API Key no encontrada. Verifica tu archivo .env');
            return;
        }
        
        if (!prompt.trim()) {
            alert('Por favor, escribe una descripción');
            return;
        }
        
        load = true;
        url = '';
        
        try {
            const body = {
                prompt: prompt,
                n: 1,
                size: "512x512"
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
                } else if (response.status === 400) {
                    errorMessage = 'Solicitud inválida - verifica los parámetros';
                }
                
                throw new Error(errorMessage);
            }
            
            const choices = await response.json();
            
            if (choices.data && choices.data[0] && choices.data[0].url) {
                url = choices.data[0].url;
                prompt = '';
            } else {
                throw new Error('No se pudo generar la imagen');
            }
        } catch (error) {
            console.error('Error:', error);
            alert(`Error al generar imagen: ${error.message}`);
        } finally {
            load = false;
        }
    };
</script>



<div class="max-w-md mx-auto bg-white rounded-xl shadow-md overflow-hidden">
  <div class="px-4 py-5 sm:px-6">
    <h2 class="text-6xl font-medium text-gray-900">Dall-E Generator</h2>
  </div>
  <div class="border-t border-gray-200">
    <div class="px-4 py-5 sm:p-6">
      <div class="mb-4">
        <textarea
            bind:value={prompt}
            class="border-2 border-pink-500 rounded-md w-full py-2 px-3"
            rows="4"
            placeholder="Escribe tu descripción aquí"
        ></textarea>
      </div>
      <div>
        <button class="px-4 py-2 text-white bg-pink-500 rounded-md hover:bg-pink-600 focus:outline-none" on:click={apiSubmit}>Enviar</button>
      </div>
      {#if url}
        <img src={url} alt="Imagen generada por IA" class="mt-4 w-full rounded-md" />
      {/if}
    {#if load}
      <Loader />
    {/if}
    </div>
  </div>
</div>
