<script>
  import imgPortal from '$lib/assets/d3b0b.png';
  import imgRegistroCapa from '$lib/assets/5eb53.png';
  import imgFormulario from '$lib/assets/4409d.png';
  import imgAccionesInmediatas from '$lib/assets/0c36a.png';
  import imgTablaAcciones from '$lib/assets/958a1.png';
  import imgIshikawa from '$lib/assets/b7eac.png';
  import imgCincoPorques from '$lib/assets/manual-5-porques.png';
  import imgPlanAccion from '$lib/assets/manual-plan-accion.png';

  const indice = [
    { id: 'm1', n: '01', t: 'Acceso y modalidades' },
    { id: 'm2', n: '02', t: 'Formulario de registro' },
    { id: 'm3', n: '03', t: 'Definición del problema' },
    { id: 'm4', n: '04', t: 'Acciones inmediatas o correctivas' },
    { id: 'm5', n: '05', t: 'Análisis de causa raíz' },
    { id: 'm6', n: '06', t: 'Plan de acción y verificación' }
  ];

  const modalidades = [
    {
      t: 'Acceso sin registro',
      d: 'Permite reportar un hallazgo o registrar una acción correctiva de forma rápida sin iniciar sesión.'
    },
    {
      t: 'Acceso usuario registrado',
      d: 'Requiere usuario y contraseña institucionales asignadas por el departamento de Calidad / TI. Otorga permisos de aprobación, asignación de responsables, análisis de causa raíz y cierre de acciones.'
    }
  ];

  const pasos = [
    { t: 'Portal de bienvenida', d: 'Ingresa a la URL del portal e identifica el menú principal.' },
    { t: 'Opción "Realizar Registro"', d: 'Haz clic directo sobre el botón destacado en el panel frontal.' },
    { t: 'Formulario express', d: 'Suministra la información del hallazgo o no conformidad detectada.' }
  ];

  const preguntas = [
    { t: '¿Qué ocurre?', d: 'Especifique el detalle exacto del fallo o desviación encontrada.' },
    { t: '¿Cuándo ocurre?', d: 'Indique el momento, fecha, turno o frecuencia con la que se manifiesta el problema.' },
    { t: '¿Dónde ocurre?', d: 'Señale la ubicación física, equipo, área o línea de proceso afectada.' }
  ];

  const acciones = [
    { t: '1. Acción', d: 'Ingrese la descripción de la medida correctiva implementada.' },
    { t: '2. Fecha', d: 'Seleccione la fecha de ejecución en el calendario desplegable.' },
    { t: '3. Responsable', d: 'Ingrese el nombre del encargado asignado a la tarea.' },
    { t: '4. Estatus', d: 'Seleccione en el menú desplegable el estado actual (Pendiente, En proceso o Ejecutada).' }
  ];

  const causasIzquierda = [
    {
      t: 'Mano de obra',
      d: 'Ingrese factores vinculados al personal (ej. Falta de capacitación, Error en la manipulación, Fatiga del operador).'
    },
    {
      t: 'Material',
      d: 'Ingrese problemas asociados a las materias primas o insumos (ej. Variación de viscosidad, Lote fuera de especificación, Empaque defectuoso).'
    },
    {
      t: 'Medición',
      d: 'Ingrese inconsistencias en las herramientas de control o métricas (ej. Manómetro descalibrado, Muestreo insuficiente).'
    },
    {
      t: 'Problema enfocado',
      d: 'El usuario debe redactar de forma clara y precisa el problema, no conformidad o desviación detectada.'
    }
  ];

  const causasDerecha = [
    {
      t: 'Máquina',
      d: 'Ingrese fallas o desajustes en los equipos (ej. Desgaste de empacadura, Falla en sensor de presión, Falta de calibración).'
    },
    {
      t: 'Método',
      d: 'Ingrese desviaciones en los procedimientos o instrucciones de trabajo (ej. Procedimiento desactualizado).'
    },
    {
      t: 'Medio ambiente',
      d: 'Ingrese condiciones del entorno que afecten el proceso (ej. Alta humedad relativa, Variación de temperatura ambiental).'
    }
  ];
</script>

<svelte:head>
  <title>Manual de Usuario — Sistema de Gestión de Acciones Correctivas</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Sora:wght@400;600;700;800&family=Instrument+Sans:wght@400;600;700&family=Inter:wght@400;600;700;900&family=Istok+Web:wght@400;700&display=swap"
    rel="stylesheet"
  />
</svelte:head>

<div class="manual">
  <header class="hero">
    <h1>Manual de usuario</h1>
    <p class="hero-sub">Sistema de Gestión de Acciones Correctivas</p>
    <div class="hero-row">
      <span class="brand">CORIMON&nbsp;/&nbsp;MONTANA PINTURAS</span>
      <a class="btn" href="#m1">Ingresar</a>
    </div>
  </header>

  <nav class="toc" aria-label="Contenido del manual">
    {#each indice as item}
      <a href="#{item.id}">
        <span class="toc-n">{item.n}</span>
        <span>{item.t}</span>
      </a>
    {/each}
  </nav>

  <section class="section" id="m1">
    <div class="wrap">
      <header class="module-head">
        <span class="kicker">Módulo 1</span>
        <h2>Acceso y modalidades de ingreso</h2>
      </header>

      <div class="grid-2">
        {#each modalidades as modalidad, i}
          <article class="card">
            <span class="card-n">0{i + 1}</span>
            <h3>{modalidad.t}</h3>
            <p>{modalidad.d}</p>
          </article>
        {/each}
      </div>
    </div>
  </section>

  <section class="section is-wine on-wine">
    <div class="wrap">
      <header class="module-head">
        <span class="kicker">Módulo 1 · Modalidad 1</span>
        <h2>Acceso sin registro</h2>
      </header>

      <div class="split">
        <ol class="steps">
          {#each pasos as paso, i}
            <li class="step">
              <span class="step-n">{i + 1}</span>
              <div>
                <h3>{paso.t}</h3>
                <p>{paso.d}</p>
              </div>
            </li>
          {/each}
        </ol>

        <figure class="shot">
          <img
            loading="lazy"
            decoding="async"
            width="795"
            height="759"
            src={imgPortal}
            alt="Portal de bienvenida con la opción Realizar Registro y el inicio de sesión"
          />
        </figure>
      </div>
    </div>
  </section>

  <section class="section is-white" id="m2">
    <div class="wrap">
      <header class="module-head">
        <span class="kicker">Módulo 2</span>
        <h2>Formulario de registro</h2>
      </header>

      <div class="split split--top">
        <div class="field-list">
          <article class="field">
            <span class="icon">
              <svg viewBox="0 0 24 24"><path d="M6 2h9l5 5v15H6z" /><path d="M9 13h6M9 17h6" /></svg>
            </span>
            <p><strong>Codificación</strong>Campo automático. El sistema genera un código único de seguimiento una vez ingresada la información.</p>
          </article>

          <article class="field">
            <span class="icon">
              <svg viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="18" rx="2" /><path d="M8 2v4M16 2v4M3 10h18" /></svg>
            </span>
            <p><strong>Fecha de Detección</strong>Selecciona el día, mes y año en que se detectó el hallazgo.</p>
          </article>

          <article class="field">
            <span class="icon">
              <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="3" /><path d="M19 12a7 7 0 0 0-.2-1.6l2-1.6-2-3.4-2.4 1a7 7 0 0 0-2.8-1.6L13 2h-4l-.6 2.8A7 7 0 0 0 5.6 6.4l-2.4-1-2 3.4 2 1.6A7 7 0 0 0 3 12" /></svg>
            </span>
            <p><strong>Proceso Afectado</strong>Selecciona del buscador la gerencia o área donde ocurrió el evento.</p>
          </article>

          <article class="field">
            <span class="icon">
              <svg viewBox="0 0 24 24"><circle cx="12" cy="8" r="4" /><path d="M4 21v-1a6 6 0 0 1 6-6h1" /><path d="M17 21l2-2 3 3" /></svg>
            </span>
            <p><strong>Dueño del Proceso</strong>Ingresa el nombre del responsable del área.</p>
          </article>

          <article class="field">
            <span class="icon">
              <svg viewBox="0 0 24 24"><circle cx="9" cy="7" r="4" /><path d="M2 21v-1a6 6 0 0 1 6-6h2a6 6 0 0 1 6 6v1" /><circle cx="18" cy="8" r="3" /><path d="M22 21v-1a5 5 0 0 0-3-4.6" /></svg>
            </span>
            <p><strong>Participantes</strong>Escribe los nombres de los colaboradores involucrados separados por comas.</p>
          </article>
        </div>

        <figure class="shot">
          <img
            loading="lazy"
            decoding="async"
            width="703"
            height="641"
            src={imgRegistroCapa}
            alt="Formulario de registro: datos del registro y responsables"
          />
        </figure>
      </div>

      <aside class="callout callout--red">
        <span class="callout-icon">
          <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="5" /><path d="M12 1v2M12 21v2M4.2 4.2l1.4 1.4M18.4 18.4l1.4 1.4M1 12h2M21 12h2M4.2 19.8l1.4-1.4M18.4 5.6l1.4-1.4" /></svg>
        </span>
        <div>
          <h3>IMPORTANTE</h3>
          <p>Completa todos los campos para asegurar un registro correcto y un mejor seguimiento.</p>
        </div>
      </aside>
    </div>
  </section>

  <section class="section" id="m3">
    <div class="wrap">
      <header class="module-head">
        <span class="kicker">Módulo 3</span>
        <h2>Definición del problema</h2>
      </header>

      <p class="lead">Describa de forma breve y clara la no conformidad o hallazgo identificado en la operación.</p>

      <div class="grid-3">
        {#each preguntas as pregunta}
          <article class="note">
            <h3>{pregunta.t}</h3>
            <p>{pregunta.d}</p>
          </article>
        {/each}
      </div>

      <figure class="shot shot--wide">
        <img
          loading="lazy"
          decoding="async"
          width="1438"
          height="776"
          src={imgFormulario}
          alt="Formulario de registro con la definición del problema detectado"
        />
      </figure>
    </div>
  </section>

  <section class="section is-white" id="m4">
    <div class="wrap">
      <header class="module-head">
        <span class="kicker">Módulo 4</span>
        <h2>Acciones inmediatas o correctivas</h2>
      </header>

      <aside class="callout callout--wine">
        <p>Haga clic en el botón "+ Agregar acción". Esto desplegará la primera fila dinámica de campos interactivos (Acción, Fecha, Responsable y Estatus).</p>
      </aside>

      <div class="split split--top">
        <div class="field-list">
          {#each acciones as accion}
            <article class="action">
              <p><strong>{accion.t}</strong>{accion.d}</p>
            </article>
          {/each}
        </div>

        <figure class="shot shot--tall shot--crop" style="--ar:1024/1080">
          <img
            loading="lazy"
            decoding="async"
            width="1024"
            height="1536"
            src={imgAccionesInmediatas}
            alt="Sección de acciones inmediatas o correcciones sin acciones registradas"
          />
        </figure>
      </div>

      <figure class="shot shot--narrow shot--crop" style="--ar:1024/940">
        <img
          loading="lazy"
          decoding="async"
          width="1024"
          height="1536"
          src={imgTablaAcciones}
          alt="Tabla de acciones registradas con una fila y el estatus de la acción"
        />
      </figure>

      <aside class="note-band">
        <span class="callout-icon">
          <svg viewBox="0 0 24 24"><circle cx="9" cy="7" r="4" /><path d="M2 21v-1a6 6 0 0 1 6-6h2a6 6 0 0 1 6 6v1" /><path d="M16 11l2 2 4-4" /></svg>
        </span>
        <p>Si el evento requiere intervenciones adicionales, vuelva a presionar "+ Agregar acción" para insertar filas consecutivas. Si necesita remover una fila ingresada por error, haga clic en el icono de Papelera al final de dicha fila.</p>
      </aside>
    </div>
  </section>

  <section class="section is-wine on-wine" id="m5">
    <div class="wrap">
      <header class="module-head">
        <span class="kicker">Módulo 5</span>
        <h2>Herramientas de análisis de causa raíz</h2>
      </header>

      <div class="tools">
        <span class="icon icon--amber">
          <svg viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5" /></svg>
        </span>
        <div>
          <p>Selección de Herramientas de Análisis de Causa Raíz — En la parte inferior del módulo, el usuario dispone de dos casillas de verificación (checkboxes) para realizar el análisis según el nivel de detalle requerido.</p>
          <ul>
            <li>Diagrama de Ishikawa</li>
            <li>Método de los 5 Porqués</li>
          </ul>
        </div>
      </div>

      <div class="band band--amber">
        <p class="istok">Diagrama de Ishikawa (Espina de Pescado): Recomendado cuando la falla puede tener múltiples causas clasificadas por categorías (Mano de obra, Maquinaria, Materiales, Métodos, Medio ambiente, Medición).</p>
      </div>

      <div class="fish">
        <div class="fish-col">
          {#each causasIzquierda as causa}
            <article class="fish-note">
              <h3>{causa.t}</h3>
              <p>{causa.d}</p>
            </article>
          {/each}
        </div>

        <figure class="shot fish-img">
          <img
            loading="lazy"
            decoding="async"
            width="1024"
            height="1536"
            src={imgIshikawa}
            alt="Diagrama de Ishikawa con las categorías de causas potenciales"
          />
        </figure>

        <div class="fish-col">
          {#each causasDerecha as causa}
            <article class="fish-note">
              <h3>{causa.t}</h3>
              <p>{causa.d}</p>
            </article>
          {/each}
        </div>
      </div>

      <div class="band band--amber">
        <p>Método de los 5 Porqués: Recomendado para profundizar de manera lineal e iterativa hasta dar con la causa origen del problema.</p>
      </div>

      <figure class="shot shot--wide">
        <img
          loading="lazy"
          decoding="async"
          width="2658"
          height="1172"
          src={imgCincoPorques}
          alt="Método de los 5 Porqués: causa potencial y las cinco preguntas con su respuesta"
        />
      </figure>
    </div>
  </section>

  <section class="section" id="m6">
    <div class="wrap">
      <header class="module-head">
        <span class="kicker">Módulo 6</span>
        <h2>Plan de acción y verificación de la eficacia</h2>
      </header>

      <p class="lead">Registre cada acción correctiva del plan con su fecha de cumplimiento y responsable. La verificación de la eficacia se documenta con su propia fecha y responsable; la acción se marca como cerrada cuando la verificación concluye.</p>

      <figure class="shot shot--wide">
        <img
          loading="lazy"
          decoding="async"
          width="2102"
          height="842"
          src={imgPlanAccion}
          alt="Tabla del plan de acción con verificación de la eficacia y responsable"
        />
      </figure>
    </div>
  </section>
</div>

<style>
  .manual {
    --cream: #f8f5f0;
    --wine-dark: #6b0606;
    --wine: #8b1a2a;
    --wine-mid: #710e0e;
    --red: #b00909;
    --red-bright: #c8102e;
    --red-accent: #9f1f1f;
    --red-orange: #d9381b;
    --amber: #ef9b14;
    --ink: #1e1e1e;
    --white: #ffffff;

    --shadow-sm: 0 1px 2px rgba(30, 30, 30, 0.06), 0 2px 6px rgba(30, 30, 30, 0.06);
    --shadow-md: 0 10px 24px rgba(30, 30, 30, 0.1), 0 2px 6px rgba(30, 30, 30, 0.06);
    --shadow-lg: 0 24px 56px rgba(107, 6, 6, 0.18);

    background: var(--cream);
    color: var(--ink);
    font-family: 'Instrument Sans', sans-serif;
    border-radius: 18px;
    overflow: hidden;
    box-shadow: var(--shadow-lg);
  }

  .manual :focus-visible {
    outline: 3px solid var(--amber);
    outline-offset: 3px;
    border-radius: 6px;
  }

  /* ---------- HERO ---------- */
  .hero {
    padding: clamp(56px, 8vw, 92px) 24px clamp(76px, 9vw, 108px);
    text-align: center;
    color: var(--white);
    background:
      radial-gradient(120% 120% at 12% 0%, rgba(217, 56, 27, 0.38) 0%, transparent 55%),
      linear-gradient(150deg, #3a0d0d 0%, var(--wine) 55%, #4a0a0a 100%);
  }

  .hero h1 {
    font-family: 'Sora', sans-serif;
    font-weight: 800;
    font-size: clamp(32px, 5.6vw, 62px);
    line-height: 1.03;
    letter-spacing: -0.02em;
    text-transform: uppercase;
    margin: 0 0 14px;
  }

  .hero-sub {
    font-family: 'Instrument Sans', sans-serif;
    font-weight: 600;
    font-size: clamp(17px, 2.6vw, 25px);
    line-height: 1.3;
    color: rgba(255, 255, 255, 0.9);
    margin: 0 0 36px;
  }

  .hero-row {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: center;
    gap: 18px;
  }

  .brand {
    display: inline-flex;
    align-items: center;
    min-height: 52px;
    padding: 0 22px;
    border-radius: 10px;
    background: var(--white);
    color: var(--wine);
    font-family: 'Sora', sans-serif;
    font-weight: 800;
    font-size: clamp(13px, 1.6vw, 17px);
    letter-spacing: 0.03em;
  }

  .btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 52px;
    padding: 0 30px;
    border-radius: 10px;
    background: var(--red-bright);
    color: var(--white);
    font-family: 'Inter', sans-serif;
    font-weight: 900;
    font-size: 16px;
    letter-spacing: 0.02em;
    text-decoration: none;
    box-shadow: var(--shadow-md);
    transition: transform 0.18s ease, background 0.18s ease;
  }

  .btn:hover {
    background: var(--red);
    transform: translateY(-1px);
  }

  /* ---------- ÍNDICE ---------- */
  .toc {
    position: relative;
    z-index: 1;
    width: min(1000px, calc(100% - 40px));
    margin: -44px auto 0;
    padding: 8px;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 4px;
    background: var(--white);
    border-radius: 16px;
    box-shadow: var(--shadow-md);
  }

  .toc a {
    display: flex;
    align-items: baseline;
    gap: 10px;
    padding: 14px 16px;
    border-radius: 10px;
    color: var(--ink);
    font-family: 'Instrument Sans', sans-serif;
    font-weight: 600;
    font-size: 15px;
    line-height: 1.3;
    text-decoration: none;
    transition: background 0.18s ease;
  }

  .toc a:hover {
    background: var(--cream);
  }

  .toc-n {
    font-family: 'Inter', sans-serif;
    font-weight: 900;
    font-size: 12px;
    letter-spacing: 0.08em;
    color: var(--red-bright);
  }

  /* ---------- SECCIONES ---------- */
  .section {
    padding: clamp(44px, 6vw, 80px) 24px;
    scroll-margin-top: 88px;
  }

  .section.is-white {
    background: var(--white);
  }

  .section.is-wine {
    background: var(--wine);
    color: var(--white);
  }

  .wrap {
    max-width: 1080px;
    margin: 0 auto;
  }

  .module-head {
    margin-bottom: clamp(28px, 4vw, 44px);
  }

  .kicker {
    display: inline-block;
    margin-bottom: 10px;
    font-family: 'Inter', sans-serif;
    font-weight: 900;
    font-size: 12px;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    color: var(--red-bright);
  }

  .module-head h2 {
    margin: 0;
    font-family: 'Sora', sans-serif;
    font-weight: 700;
    font-size: clamp(24px, 3.4vw, 34px);
    line-height: 1.15;
    letter-spacing: -0.01em;
  }

  .on-wine .kicker {
    color: var(--amber);
  }

  .on-wine .module-head h2 {
    color: var(--white);
  }

  .lead {
    max-width: 820px;
    margin: -12px 0 clamp(28px, 4vw, 40px);
    font-family: 'Instrument Sans', sans-serif;
    font-weight: 600;
    font-size: 18px;
    line-height: 1.55;
    color: var(--wine-mid);
  }

  /* ---------- LAYOUTS ---------- */
  .grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
  }

  .grid-3 {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    margin-bottom: 32px;
  }

  .split {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: clamp(28px, 4vw, 48px);
    align-items: center;
  }

  .split--top {
    align-items: start;
  }

  /* ---------- MÓDULO 1 ---------- */
  .card {
    padding: 28px;
    background: var(--white);
    border-top: 5px solid var(--wine);
    border-radius: 14px;
    box-shadow: var(--shadow-md);
  }

  .card-n {
    display: block;
    margin-bottom: 14px;
    font-family: 'Inter', sans-serif;
    font-weight: 900;
    font-size: 13px;
    letter-spacing: 0.14em;
    color: var(--red-orange);
  }

  .card h3 {
    margin: 0 0 8px;
    font-family: 'Instrument Sans', sans-serif;
    font-weight: 700;
    font-size: 23px;
    color: var(--wine-mid);
  }

  .card p {
    margin: 0;
    font-family: 'Instrument Sans', sans-serif;
    font-weight: 600;
    font-size: 17px;
    line-height: 1.5;
    color: var(--wine-mid);
  }

  /* ---------- PASOS ---------- */
  .steps {
    display: flex;
    flex-direction: column;
    gap: 14px;
    margin: 0;
    padding: 0;
    list-style: none;
  }

  .step {
    display: flex;
    align-items: flex-start;
    gap: 16px;
    padding: 18px 20px;
    background: var(--cream);
    border-radius: 12px;
    box-shadow: var(--shadow-sm);
  }

  .step-n {
    display: flex;
    align-items: center;
    justify-content: center;
    flex: none;
    width: 34px;
    height: 34px;
    border-radius: 50%;
    background: var(--amber);
    color: var(--ink);
    font-family: 'Inter', sans-serif;
    font-weight: 900;
    font-size: 15px;
  }

  .step h3 {
    margin: 0 0 3px;
    font-family: 'Sora', sans-serif;
    font-weight: 700;
    font-size: 17px;
    color: var(--wine-mid);
  }

  .step p {
    margin: 0;
    font-family: 'Instrument Sans', sans-serif;
    font-weight: 600;
    font-size: 15px;
    line-height: 1.45;
    color: var(--ink);
  }

  /* ---------- IMÁGENES ---------- */
  .shot {
    margin: 0;
    padding: 10px;
    background: var(--white);
    border-radius: 14px;
    box-shadow: var(--shadow-md);
  }

  .shot img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 8px;
  }

  .shot--tall {
    max-width: 480px;
    margin: 0 auto;
  }

  .shot--narrow {
    max-width: 660px;
    margin: 32px auto 0;
  }

  .shot--wide {
    margin-top: 32px;
  }

  .shot--crop img {
    aspect-ratio: var(--ar);
    object-fit: cover;
    object-position: top;
  }

  /* ---------- CAMPOS ---------- */
  .field-list {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .field {
    display: flex;
    align-items: flex-start;
    gap: 16px;
    padding: 16px 20px;
    background: var(--white);
    border-left: 5px solid var(--red-accent);
    border-radius: 10px;
    box-shadow: var(--shadow-sm);
  }

  .icon {
    display: flex;
    align-items: center;
    justify-content: center;
    flex: none;
    width: 42px;
    height: 42px;
    border-radius: 50%;
    background: var(--cream);
  }

  .icon svg {
    width: 21px;
    height: 21px;
    fill: none;
    stroke: var(--wine);
    stroke-width: 2;
    stroke-linecap: round;
    stroke-linejoin: round;
  }

  .field p {
    margin: 0;
    font-family: 'Instrument Sans', sans-serif;
    font-weight: 600;
    font-size: 15px;
    line-height: 1.5;
  }

  .field strong {
    display: block;
    margin-bottom: 2px;
    font-family: 'Sora', sans-serif;
    font-weight: 700;
    font-size: 15px;
    color: var(--wine-mid);
  }

  /* ---------- CALLOUTS ---------- */
  .callout {
    display: flex;
    align-items: center;
    gap: 20px;
    padding: 22px 26px;
    border-radius: 14px;
    box-shadow: var(--shadow-md);
  }

  .callout--red {
    margin-top: 40px;
    background: var(--red-bright);
    color: var(--white);
  }

  .callout--wine {
    margin-bottom: 32px;
    background: var(--wine);
    color: var(--white);
  }

  .callout h3 {
    margin: 0 0 4px;
    font-family: 'Sora', sans-serif;
    font-weight: 700;
    font-size: 18px;
    letter-spacing: 0.06em;
  }

  .callout p {
    margin: 0;
    font-family: 'Inter', sans-serif;
    font-weight: 700;
    font-size: 17px;
    line-height: 1.35;
  }

  .callout--wine p {
    font-size: 18px;
  }

  .callout-icon {
    display: flex;
    align-items: center;
    justify-content: center;
    flex: none;
    width: 48px;
    height: 48px;
    border-radius: 50%;
    background: var(--white);
  }

  .callout-icon svg {
    width: 24px;
    height: 24px;
    fill: none;
    stroke: var(--red-bright);
    stroke-width: 2;
    stroke-linecap: round;
    stroke-linejoin: round;
  }

  /* ---------- MÓDULO 3 ---------- */
  .note {
    padding: 20px;
    background: var(--white);
    border-top: 4px solid var(--red-orange);
    border-radius: 12px;
    box-shadow: var(--shadow-sm);
  }

  .note h3 {
    margin: 0 0 6px;
    font-family: 'Sora', sans-serif;
    font-weight: 700;
    font-size: 16px;
    color: var(--wine-mid);
  }

  .note p {
    margin: 0;
    font-family: 'Instrument Sans', sans-serif;
    font-weight: 600;
    font-size: 15px;
    line-height: 1.5;
  }

  /* ---------- MÓDULO 4 ---------- */
  .action {
    padding: 16px 20px;
    background: var(--red-orange);
    color: var(--white);
    border-radius: 10px;
    box-shadow: var(--shadow-sm);
  }

  .action p {
    margin: 0;
    font-family: 'Sora', sans-serif;
    font-weight: 600;
    font-size: 15px;
    line-height: 1.45;
  }

  .action strong {
    display: block;
    margin-bottom: 2px;
    font-weight: 700;
    font-size: 16px;
  }

  .note-band {
    display: flex;
    align-items: center;
    gap: 20px;
    margin-top: 32px;
    padding: 22px 26px;
    background: var(--red);
    color: var(--white);
    border-radius: 14px;
    box-shadow: var(--shadow-md);
  }

  .note-band p {
    margin: 0;
    font-family: 'Sora', sans-serif;
    font-weight: 600;
    font-size: 15px;
    line-height: 1.5;
  }

  .note-band .callout-icon svg {
    stroke: var(--red);
  }

  /* ---------- MÓDULO 5 ---------- */
  .tools {
    display: flex;
    align-items: flex-start;
    gap: 20px;
    padding: 26px 30px;
    background: var(--red);
    border-radius: 14px;
    box-shadow: var(--shadow-md);
  }

  .icon--amber {
    width: 46px;
    height: 46px;
    background: var(--amber);
  }

  .icon--amber svg {
    stroke: var(--ink);
  }

  .tools p {
    margin: 0;
    font-family: 'Sora', sans-serif;
    font-weight: 600;
    font-size: 15px;
    line-height: 1.5;
  }

  .tools ul {
    display: grid;
    gap: 8px;
    margin: 14px 0 0;
    padding: 0;
    list-style: none;
  }

  .tools li {
    display: flex;
    align-items: center;
    gap: 10px;
    font-family: 'Sora', sans-serif;
    font-weight: 700;
    font-size: 15px;
  }

  .tools li::before {
    content: '✓';
    color: var(--amber);
    font-weight: 900;
  }

  .band {
    margin-top: 28px;
    padding: 20px 26px;
    border-radius: 12px;
  }

  .band--amber {
    background: var(--amber);
    color: var(--ink);
  }

  .band p {
    max-width: 900px;
    margin: 0 auto;
    text-align: center;
    font-family: 'Inter', sans-serif;
    font-weight: 600;
    font-size: 18px;
    line-height: 1.5;
  }

  .band .istok {
    font-family: 'Istok Web', serif;
    font-weight: 700;
    font-size: 19px;
  }

  .fish {
    display: grid;
    grid-template-columns: 1fr minmax(260px, 360px) 1fr;
    grid-template-areas: 'izq img der';
    gap: 20px;
    align-items: center;
    margin-top: 28px;
  }

  .fish-col {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .fish-col:first-child {
    grid-area: izq;
  }

  .fish-col:last-child {
    grid-area: der;
  }

  .fish-img {
    grid-area: img;
  }

  .fish-note {
    padding: 16px 18px;
    background: var(--cream);
    color: var(--ink);
    border-radius: 12px;
    box-shadow: var(--shadow-sm);
  }

  .fish-note h3 {
    margin: 0 0 4px;
    font-family: 'Inter', sans-serif;
    font-weight: 700;
    font-size: 15px;
    color: var(--wine-mid);
  }

  .fish-note p {
    margin: 0;
    font-family: 'Inter', sans-serif;
    font-weight: 600;
    font-size: 13px;
    line-height: 1.45;
  }

  /* ---------- RESPONSIVE ---------- */
  @media (max-width: 960px) {
    .grid-2,
    .grid-3,
    .split {
      grid-template-columns: 1fr;
    }

    .toc {
      grid-template-columns: repeat(2, 1fr);
    }

    .fish {
      grid-template-columns: 1fr;
      grid-template-areas: 'img' 'izq' 'der';
    }

    .fish-img {
      max-width: 340px;
      margin: 0 auto;
    }
  }

  @media (max-width: 600px) {
    .toc {
      grid-template-columns: 1fr;
    }

    .hero-row {
      flex-direction: column;
    }

    .brand,
    .btn {
      width: 100%;
    }

    .callout,
    .note-band {
      flex-direction: column;
      align-items: flex-start;
    }
  }
</style>
