# nexilium_ai.py - Version fonctionnelle simplifiée
import streamlit as st
import hashlib
import json
import time
import random
from datetime import datetime

# Configuration de la page
st.set_page_config(
    page_title="Nexilium AI",
    page_icon="🧠",
    layout="wide"
)

# Style CSS personnalisé (noir/blanc inversé)
st.markdown("""
<style>
    /* Fond noir */
    .stApp {
        background-color: #000000;
    }
    
    /* Texte blanc */
    .stApp, .stMarkdown, .stText, label {
        color: #ffffff !important;
    }
    
    /* Inputs avec fond blanc et texte noir */
    .stTextInput > div > div > input {
        background-color: #ffffff !important;
        color: #000000 !important;
    }
    
    .stTextArea > div > div > textarea {
        background-color: #ffffff !important;
        color: #000000 !important;
    }
    
    /* Bouton bleu */
    .stButton > button {
        background-color: #0066cc !important;
        color: white !important;
        border-radius: 8px !important;
        border: none !important;
    }
    
    /* Animation clignotement */
    @keyframes blink {
        0%, 100% { opacity: 1; }
        50% { opacity: 0.3; }
    }
    
    .blinking {
        animation: blink 0.8s infinite;
    }
    
    /* Messages de chat */
    .user-msg {
        background-color: #0066cc;
        color: white;
        padding: 10px;
        border-radius: 10px;
        margin: 5px 0;
        text-align: right;
    }
    
    .ai-msg {
        background-color: #333333;
        color: white;
        padding: 10px;
        border-radius: 10px;
        margin: 5px 0;
    }
    
    /* Avertissement */
    .warning {
        background-color: #ff4444;
        color: white;
        padding: 10px;
        border-radius: 8px;
        text-align: center;
        font-size: 12px;
        margin: 10px 0;
    }
    
    /* Logo */
    .logo-text {
        font-size: 24px;
        font-weight: bold;
        color: white;
        text-align: center;
    }
</style>
""", unsafe_allow_html=True)

# Initialisation des sessions
if 'logged_in' not in st.session_state:
    st.session_state.logged_in = False
if 'user_email' not in st.session_state:
    st.session_state.user_email = None
if 'chats' not in st.session_state:
    st.session_state.chats = {}
if 'current_chat' not in st.session_state:
    st.session_state.current_chat = None
if 'users' not in st.session_state:
    st.session_state.users = {}

# Base de données simulée (stockée en mémoire)
def init_demo_users():
    if not st.session_state.users:
        st.session_state.users["demo@nexilium.com"] = {
            "password": hashlib.sha256("demo123456".encode()).hexdigest(),
            "birthdate": "2000-01-01",
            "created_at": datetime.now().isoformat()
        }

init_demo_users()

# Fonctions d'authentification
def hash_password(pwd):
    return hashlib.sha256(pwd.encode()).hexdigest()

# Fonction IA améliorée
def ai_response(message, language="fr"):
    """Génère une réponse intelligente"""
    msg_lower = message.lower()
    
    # Détection de la langue
    if any(c in message for c in "éèêàùçîï"):
        language = "fr"
    else:
        language = "en"
    
    # Mots de passe secrets
    if "èèè('_-_à)'453456(0+-0-09è78+-t-70vy86t8+--89 456-bv" in message:
        return "🔐 **Quelle est le Mot De Passe ?** L'accès est sécurisé."
    
    if message.strip() == "2012":
        return """⚠️ **ALERTE SÉCURITÉ** ⚠️

Mot De Passe Correct - Nexilium Dark est transformé en objet interdit.

*Un email d'alerte a été envoyé à votre adresse.*"""
    
    # Analyse de liens
    if message.startswith("http://") or message.startswith("https://"):
        return f"""🔗 **Analyse du lien :** {message}

**Résumé :** Ce lien a été analysé par Nexilium AI.
**Sécurité :** Vérification en cours...
**Recommandation :** Restez vigilant sur les liens inconnus."""
    
    # Questions fréquentes
    if "bonjour" in msg_lower or "hello" in msg_lower or "salut" in msg_lower:
        return "👋 Bonjour ! Je suis Nexilium AI. Comment puis-je vous aider aujourd'hui ?"
    
    if "comment" in msg_lower and ("ia" in msg_lower or "fonctionne" in msg_lower):
        return """🤖 **Comment fonctionne Nexilium AI ?**

Nexilium AI utilise des algorithmes avancés pour analyser vos questions et fournir des réponses précises. Je peux :
- Répondre à vos questions
- Analyser des liens
- Discuter sur divers sujets
- Vous aider dans vos recherches

*Note : L'IA peut faire des erreurs. Vérifiez les informations importantes.*"""
    
    if "merci" in msg_lower:
        return "🌟 Avec plaisir ! N'hésitez pas si vous avez d'autres questions."
    
    # Réponse générique
    responses = [
        f"📚 **Analyse en cours...**\n\nJe comprends votre question sur « {message[:50]} ». Voici ce que je peux vous dire :\n\n" + 
        "Les informations que vous demandez sont intéressantes. Nexilium AI a analysé plusieurs sources pour vous fournir cette réponse.\n\n" +
        "*Souhaitez-vous plus de détails ?*",
        
        f"🧠 **Réflexion avancée**\n\nVotre question sur « {message[:50]} » mérite une attention particulière.\n\n" +
        "Après analyse, voici les points clés à retenir. N'hésitez pas à reformuler si besoin.",
        
        f"✨ **Analyse Nexilium**\n\nMerci pour votre question. Concernant « {message[:50]} », plusieurs aspects sont à considérer.\n\n" +
        "Je vous invite à préciser votre demande pour une réponse plus ciblée."
    ]
    return random.choice(responses)

# Interface de connexion
if not st.session_state.logged_in:
    col1, col2, col3 = st.columns([1, 2, 1])
    
    with col2:
        st.markdown('<div class="logo-text">🧠 NEXILIUM AI</div>', unsafe_allow_html=True)
        st.markdown("---")
        
        tab1, tab2 = st.tabs(["🔐 Connexion", "📝 Inscription"])
        
        with tab1:
            email = st.text_input("Email", key="login_email")
            password = st.text_input("Mot de passe", type="password", key="login_password")
            
            if st.button("Se connecter", use_container_width=True):
                if email in st.session_state.users:
                    if st.session_state.users[email]["password"] == hash_password(password):
                        st.session_state.logged_in = True
                        st.session_state.user_email = email
                        st.rerun()
                    else:
                        st.error("❌ Mot de passe incorrect")
                else:
                    st.error("❌ Email non trouvé")
            
            st.markdown("---")
            if st.button("Mot de passe oublié ?", use_container_width=True):
                st.info("📧 Contactez le support : support@nexilium.com")
        
        with tab2:
            birthdate = st.date_input("Date de naissance")
            email = st.text_input("Email", key="reg_email")
            password = st.text_input("Mot de passe (8 caractères min)", type="password", key="reg_password")
            confirm = st.text_input("Confirmer le mot de passe", type="password")
            
            if st.button("S'inscrire", use_container_width=True):
                if len(password) < 8:
                    st.error("❌ Le mot de passe doit contenir au moins 8 caractères")
                elif password != confirm:
                    st.error("❌ Les mots de passe ne correspondent pas")
                elif email in st.session_state.users:
                    st.error("❌ Cet email est déjà utilisé")
                else:
                    st.session_state.users[email] = {
                        "password": hash_password(password),
                        "birthdate": str(birthdate),
                        "created_at": datetime.now().isoformat()
                    }
                    st.success("✅ Inscription réussie ! Connectez-vous.")

# Interface principale
else:
    # Sidebar
    with st.sidebar:
        st.markdown("## 🧠 NEXILIUM")
        st.markdown("---")
        
        # Nouveau chat
        if st.button("➕ Nouveau Chat", use_container_width=True):
            chat_id = str(int(time.time()))
            st.session_state.chats[chat_id] = {
                "name": "Untitled Name.Chat",
                "messages": []
            }
            st.session_state.current_chat = chat_id
            st.rerun()
        
        st.markdown("---")
        
        # Liste des chats
        st.markdown("### 💬 Historique")
        for chat_id, chat in st.session_state.chats.items():
            col1, col2 = st.columns([3, 1])
            with col1:
                if st.button(f"📄 {chat['name'][:20]}", key=chat_id, use_container_width=True):
                    st.session_state.current_chat = chat_id
                    st.rerun()
            with col2:
                if st.button("✏️", key=f"edit_{chat_id}"):
                    new_name = st.text_input("Nouveau nom", value=chat['name'], key=f"input_{chat_id}")
                    if new_name:
                        st.session_state.chats[chat_id]['name'] = new_name
                        st.rerun()
        
        st.markdown("---")
        st.markdown('<div class="warning">⚠️ L\'IA PEUT FAIRE DES ERREURS<br>RENSEIGNEZ-VOUS D\'ABORD</div>', unsafe_allow_html=True)
        st.markdown("---")
        
        # Info utilisateur
        st.markdown(f"**👤 Connecté :** {st.session_state.user_email[:20]}...")
        if st.button("🚪 Déconnexion", use_container_width=True):
            st.session_state.logged_in = False
            st.session_state.user_email = None
            st.rerun()
    
    # Zone principale
    if st.session_state.current_chat is None and st.session_state.chats:
        st.session_state.current_chat = list(st.session_state.chats.keys())[0]
    
    if st.session_state.current_chat:
        chat = st.session_state.chats[st.session_state.current_chat]
        
        # Titre du chat
        st.markdown(f"## 💬 {chat['name']}")
        st.markdown("---")
        
        # Affichage des messages
        for msg in chat['messages']:
            if msg['role'] == 'user':
                st.markdown(f'<div class="user-msg">👤 {msg["content"]}</div>', unsafe_allow_html=True)
            else:
                st.markdown(f'<div class="ai-msg">🧠 {msg["content"]}</div>', unsafe_allow_html=True)
        
        # Zone de saisie
        st.markdown("---")
        user_input = st.text_area("✏️ Votre message :", placeholder="Écrivez votre question ici...", height=100)
        
        col1, col2, col3 = st.columns([4, 1, 4])
        with col2:
            if st.button("📤 Envoyer", use_container_width=True):
                if user_input.strip():
                    # Ajouter le message utilisateur
                    chat['messages'].append({"role": "user", "content": user_input})
                    
                    # Afficher l'animation de réflexion
                    with st.spinner("🧠 Nexilium AI réfléchit..."):
                        time.sleep(1)
                        # Détecter la langue
                        lang = "fr" if any(ord(c) > 127 for c in user_input) else "en"
                        # Générer la réponse
                        response = ai_response(user_input, lang)
                    
                    # Ajouter la réponse
                    chat['messages'].append({"role": "assistant", "content": response})
                    st.rerun()
    else:
        st.info("💡 Cliquez sur « Nouveau Chat » pour commencer une conversation avec Nexilium AI")

# Pied de page
st.markdown("---")
st.markdown("<center>Nexilium AI © 2024 - Intelligence Artificielle Avancée</center>", unsafe_allow_html=True)
