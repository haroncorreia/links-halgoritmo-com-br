<template>
  <q-page class="linktree-page">
    <!-- Container principal da página -->
    <div class="page-container">
      <!-- Seção do perfil (foto, nome e bio) -->
      <div class="profile-section">
        <!-- Avatar/Logo da empresa -->
        <div class="avatar-container">
          <q-avatar size="240px" class="company-avatar">
            <img src="~/assets/halgoritmo-logo.png" alt="Halgoritmo Logo" />
          </q-avatar>
        </div>

        <!-- Nome da empresa -->
        <!-- <h1 class="company-name">HALGORITMO</h1> -->

        <!-- Bio da empresa -->
        <p class="company-bio">
          Somos especialista em desenvolvimento de softwares, sites e aplicativos para celular.
        </p>
        <!-- <h4>Fala com a gente! 👨‍💻</h4> -->
      </div>

      <!-- Seção dos links principais -->
      <div class="links-section">
        <!-- Botão Site Oficial -->
        <a
          href="https://www.halgoritmo.com.br"
          target="_blank"
          rel="noopener noreferrer"
          class="link-button"
        >
          <q-icon name="language" size="24px" class="link-icon" />
          <span class="link-text">Visite nosso Website 🌍</span>
          <q-icon name="open_in_new" size="18px" class="external-icon" />
        </a>

        <!-- Botão Conheça nossos serviços -->
        <a
          href="https://www.halgoritmo.com.br/?page_id=24"
          target="_blank"
          rel="noopener noreferrer"
          class="link-button"
        >
          <q-icon name="build" size="24px" class="link-icon" />
          <span class="link-text">Conheça nossos Serviços 🔧</span>
          <q-icon name="open_in_new" size="18px" class="external-icon" />
        </a>

        <!-- Botão Portfólio -->
        <a
          href="https://www.halgoritmo.com.br/?page_id=903"
          target="_blank"
          rel="noopener noreferrer"
          class="link-button"
        >
          <q-icon name="work" size="24px" class="link-icon" />
          <span class="link-text">Veja nosso Portfólio de Projetos 👨‍💻</span>
          <q-icon name="open_in_new" size="18px" class="external-icon" />
        </a>

        <!-- Botão WhatsApp -->
        <a
          href="https://wa.me/5568992810889?text=Ol%C3%A1%2C%20vim%20do%20instagram%20e%20gostaria%20de%20saber%20mais%20informa%C3%A7%C3%B5es%20sobre%20a%20Halgoritmo."
          target="_blank"
          rel="noopener noreferrer"
          class="link-button whatsapp-button"
        >
          <q-icon name="fa-brands fa-square-whatsapp" size="24px" class="link-icon" />
          <span class="link-text">Quer saber mais? Chama no WhatsApp! 💬</span>
          <q-icon name="open_in_new" size="18px" class="external-icon" />
        </a>

        <!-- Botão Instagram -->
        <a
          href="https://instagram.com/halgoritmo"
          target="_blank"
          rel="noopener noreferrer"
          class="link-button instagram-button"
        >
          <q-icon name="fa-brands fa-square-instagram" size="24px" class="link-icon" />
          <span class="link-text">Ou visite nosso Instagram 📷</span>
          <q-icon name="open_in_new" size="18px" class="external-icon" />
        </a>
      </div>

      <!-- Rodapé com direitos autorais -->
      <div class="footer-section">
        <p class="footer-text">
          © {{ new Date().getFullYear() }} Halgoritmo Serviços Digitais<br />
          <span class="footer-subtitle">Transformando ideias em soluções digitais</span>
        </p>
      </div>
    </div>
  </q-page>
</template>

<script>
import { defineComponent } from 'vue'

export default defineComponent({
  name: 'IndexPage',

  mounted() {
    // Define o título da página
    document.title = 'Halgoritmo - Links'

    // Define a meta description para SEO
    const metaDescription = document.querySelector('meta[name="description"]')
    if (metaDescription) {
      metaDescription.setAttribute(
        'content',
        'Halgoritmo Serviços Digitais - Desenvolvimento de softwares, sites e aplicativos',
      )
    }
  },
})
</script>

<style lang="scss" scoped>
/* ===== VARIÁVEIS DE CORES ===== */
$primary-blue: #38b6ff; // Azul claro
$dark-blue: #0652e9; // Azul escuro
$background: #ffffff; // Fundo branco
$text-dark: #424242; // Cinza escuro
$text-light: #757575; // Cinza claro
$shadow: rgba(0, 0, 0, 0.1); // Sombra suave

/* ===== ESTILO GERAL DA PÁGINA ===== */
.linktree-page {
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  min-height: 100vh;
  padding: 20px;
  display: flex;
  justify-content: center;
  align-items: flex-start;
}

/* ===== CONTAINER PRINCIPAL ===== */
.page-container {
  max-width: 500px;
  width: 100%;
  background: $background;
  border-radius: 20px;
  box-shadow: 0 10px 30px $shadow;
  padding: 40px 30px;
  margin-top: 20px;

  /* Animação suave ao carregar */
  animation: fadeInUp 0.6s ease-out;
}

/* ===== SEÇÃO DO PERFIL ===== */
.profile-section {
  text-align: center;
  margin-bottom: 40px;
}

.avatar-container {
  margin-bottom: 20px;

  .company-avatar {
    border: 4px solid $primary-blue;
    box-shadow: 0 4px 15px rgba($primary-blue, 0.3);
    transition:
      transform 0.3s ease,
      box-shadow 0.3s ease;

    &:hover {
      transform: scale(1.05);
      box-shadow: 0 6px 20px rgba($primary-blue, 0.4);
    }
  }
}

.company-name {
  font-size: 28px;
  font-weight: 700;
  color: $text-dark;
  margin: 0 0 15px 0;
  line-height: 1.2;

  /* Gradiente sutil no texto */
  background: linear-gradient(135deg, $dark-blue, $primary-blue);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.company-bio {
  font-size: 16px;
  color: $text-light;
  line-height: 1.5;
  margin: 0;
  max-width: 400px;
  margin: 0 auto;
}

/* ===== SEÇÃO DOS LINKS ===== */
.links-section {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-bottom: 40px;
}

/* ===== ESTILO DOS BOTÕES DE LINK ===== */
.link-button {
  display: flex;
  align-items: center;
  padding: 18px 24px;
  background: $background;
  border: 2px solid #e0e0e0;
  border-radius: 12px;
  text-decoration: none;
  color: $text-dark;
  font-size: 16px;
  font-weight: 600;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;

  /* Efeito de gradiente sutil no hover */
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba($primary-blue, 0.1), transparent);
    transition: left 0.5s ease;
  }

  &:hover {
    border-color: $primary-blue;
    box-shadow: 0 6px 20px rgba($primary-blue, 0.2);
    transform: translateY(-2px);

    &::before {
      left: 100%;
    }

    .link-icon {
      color: $primary-blue;
      transform: scale(1.1);
    }

    .external-icon {
      transform: translate(3px, -3px);
      opacity: 1;
    }
  }

  /* Efeito ativo (quando clicado) */
  &:active {
    transform: translateY(0);
    box-shadow: 0 2px 10px rgba($primary-blue, 0.3);
  }
}

/* ===== ÍCONES DOS BOTÕES ===== */
.link-icon {
  margin-right: 16px;
  color: $text-light;
  transition: all 0.3s ease;
}

.link-text {
  flex: 1;
  text-align: left;
}

.external-icon {
  opacity: 0.6;
  transition: all 0.3s ease;
}

/* ===== BOTÕES ESPECIAIS (WhatsApp e Instagram) ===== */
.whatsapp-button:hover {
  border-color: #25d366;
  box-shadow: 0 6px 20px rgba(37, 211, 102, 0.2);

  .link-icon {
    color: #25d366;
  }
}

.instagram-button:hover {
  border-color: #e4405f;
  box-shadow: 0 6px 20px rgba(228, 64, 95, 0.2);

  .link-icon {
    color: #e4405f;
  }
}

/* ===== RODAPÉ ===== */
.footer-section {
  text-align: center;
  border-top: 1px solid #f0f0f0;
  padding-top: 30px;
}

.footer-text {
  font-size: 14px;
  color: $text-light;
  margin: 0;
  line-height: 1.5;
}

.footer-subtitle {
  font-size: 12px;
  color: #999;
  font-style: italic;
}

/* ===== ANIMAÇÕES ===== */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* ===== RESPONSIVIDADE ===== */

/* Tablets */
@media (max-width: 768px) {
  .linktree-page {
    padding: 15px;
  }

  .page-container {
    padding: 30px 20px;
    margin-top: 10px;
  }

  .company-name {
    font-size: 24px;
  }

  .company-bio {
    font-size: 15px;
  }
}

/* Smartphones */
@media (max-width: 480px) {
  .linktree-page {
    padding: 10px;
  }

  .page-container {
    padding: 25px 15px;
    border-radius: 15px;
  }

  .avatar-container .company-avatar {
    width: 100px;
    height: 100px;
  }

  .company-name {
    font-size: 22px;
  }

  .company-bio {
    font-size: 14px;
  }

  .link-button {
    padding: 16px 20px;
    font-size: 15px;
  }

  .link-icon {
    margin-right: 12px;
  }
}

/* Smartphones pequenos */
@media (max-width: 360px) {
  .page-container {
    padding: 20px 12px;
  }

  .company-name {
    font-size: 20px;
  }

  .link-button {
    padding: 14px 16px;
    font-size: 14px;
  }
}
</style>
