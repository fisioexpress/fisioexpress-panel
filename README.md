# fisioexpress-panel

Pantalla «📋 Ver ficha» del bot de Fisio Express (Mini App de Telegram).

**No contiene datos de pacientes.** Al abrirse desde el botón de Telegram, pide la ficha a la función `panel`
de Supabase (servidores en la UE) enviando la firma de Telegram del usuario (`initData`). La función comprueba
la firma y solo responde a las cuentas autorizadas (Luis y Javi).

Se publica con GitHub Pages desde la rama `main`.
