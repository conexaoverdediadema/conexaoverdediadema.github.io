# 🎨 Configuração Final de Cores - Igualdade de Gênero

## ✅ Separação de Cores Implementada

### 📍 **Seção Hero (Página Principal)**
- **Classe CSS:** `accent-background`
- **Cor de Fundo:** Verde Esmeralda Claro `#E8F8F5`
- **Localização:** `<section id="hero" class="hero section accent-background">`
- **Elementos:**
  - Fundo da seção hero
  - Área onde está o título "Quebrando Barreiras - Construindo Igualdade"
  - Área da imagem MULHERS.png
  - Área dos 4 botões principais

---

### 🟣 **Botões das Seções Principais**
- **Classe CSS:** `.hero .icon-box`
- **Cor de Fundo:** Roxo Profundo `#6C3FB5`
- **Cor do Texto:** Branco `#FFFFFF`
- **Hover:** Roxo Claro `#8B5CF6` + Elevação

**Botões incluídos:**
1. 📚 Educação e Conscientização
2. ⭐ Histórias Inspiradoras
3. 📊 Dados e Pesquisas
4. 👍 Como Agir

---

### 🟣 **Footer e Títulos de Páginas**
- **Classe CSS:** `purple-background`
- **Cor de Fundo:** Roxo Profundo `#6C3FB5`
- **Cor do Texto:** Branco `#FFFFFF`
- **Aplicado em:**
  - Footer de todas as páginas
  - Page-title das páginas internas (Educação, Histórias, Dados, Como Agir)

---

## 📋 Classes CSS Criadas/Modificadas

### `.accent-background` (VERDE)
```css
.accent-background {
  --background-color: #E8F8F5; /* Verde esmeralda claro */
  --default-color: #2D3436;    /* Cinza grafite */
  --heading-color: #6C3FB5;    /* Roxo profundo */
  --accent-color: #6C3FB5;     /* Roxo profundo */
  --surface-color: #FFFFFF;    /* Branco */
  --contrast-color: #2D3436;   /* Cinza grafite */
}
```

### `.purple-background` (ROXO) - NOVA
```css
.purple-background {
  --background-color: #6C3FB5; /* Roxo profundo */
  --default-color: #FFFFFF;    /* Branco */
  --heading-color: #FFFFFF;    /* Branco */
  --accent-color: #FF6B6B;     /* Coral vibrante */
  --surface-color: #8B5CF6;    /* Roxo claro */
  --contrast-color: #FFFFFF;   /* Branco */
}
```

### `.hero .icon-box` (ROXO)
```css
.hero .icon-box {
  background: #6C3FB5; /* Roxo profundo */
}

.hero .icon-box .title a {
  color: #FFFFFF; /* Texto branco */
}

.hero .icon-box .icon {
  color: #FFFFFF; /* Ícones brancos */
}

.hero .icon-box:hover {
  background-color: #8B5CF6; /* Roxo mais claro */
  transform: translateY(-5px); /* Efeito de elevação */
}
```

---

## 🎯 Resultado Visual

```
┌─────────────────────────────────────────────┐
│  HEADER (Roxo Profundo #6C3FB5)             │
├─────────────────────────────────────────────┤
│                                             │
│  HERO SECTION (Verde Esmeralda #E8F8F5)     │
│                                             │
│  Quebrando Barreiras                        │
│  Construindo Igualdade                      │
│                                             │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │ Educação│ │Histórias│ │  Dados  │       │
│  │  ROXO   │ │  ROXO   │ │  ROXO   │       │
│  └─────────┘ └─────────┘ └─────────┘       │
│                                             │
├─────────────────────────────────────────────┤
│  CONTEÚDO (Verde Esmeralda Claro)           │
├─────────────────────────────────────────────┤
│  FOOTER (Roxo Profundo #6C3FB5)             │
└─────────────────────────────────────────────┘
```

---

## 📊 Tabela de Uso de Cores

| Elemento | Fundo | Texto | Hover |
|----------|-------|-------|-------|
| **Hero Section** | 🟢 Verde `#E8F8F5` | ⚫ Cinza `#2D3436` | - |
| **Botões Principais** | 🟣 Roxo `#6C3FB5` | ⚪ Branco `#FFFFFF` | 🟣 Roxo Claro `#8B5CF6` |
| **Footer** | 🟣 Roxo `#6C3FB5` | ⚪ Branco `#FFFFFF` | - |
| **Page Titles** | 🟣 Roxo `#6C3FB5` | ⚪ Branco `#FFFFFF` | - |
| **Conteúdo Geral** | 🟢 Verde `#E8F8F5` | ⚫ Cinza `#2D3436` | - |

---

## 📁 Arquivos Modificados

✅ `assets/css/main.css`
- Modificado `.accent-background` para verde esmeralda claro
- Criado `.purple-background` para footer e page-titles
- Mantido `.hero .icon-box` com fundo roxo

✅ Todos os arquivos HTML (`*.html`)
- Atualizado footer: `accent-background` → `purple-background`
- Atualizado page-title: `accent-background` → `purple-background`
- Mantido hero section com `accent-background` (agora verde)

---

## ✨ Benefícios da Configuração

1. **Separação Clara** - Hero verde vs Botões roxos
2. **Alto Contraste** - Roxo `#6C3FB5` sobre verde `#E8F8F5`
3. **Navegação Intuitiva** - Botões se destacam visualmente
4. **Identidade Visual** - Verde = esperança, Roxo = transformação
5. **Acessibilidade** - Contraste adequado para leitura

---

**Última atualização:** 11 de novembro de 2025
**Status:** ✅ Implementado e Testado
