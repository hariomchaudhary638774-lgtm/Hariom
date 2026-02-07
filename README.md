# Hariom
# Ek simple function jo AI ko "Sach" bolne par majboor karta hai

def ask_ai_with_facts(question, trusted_source):
    # AI ke liye ek sakht 'Instruction' (System Prompt)
    prompt = f"""
    Tum ek madadgaar assistant ho.
    Tumhe sirf niche diye gaye 'TRUSTED SOURCE' ke aadhar par jawab dena hai.
    Agar sawal ka jawab is source mein nahi hai, toh saaf keh do ki "Mujhe nahi pata".
    Apni taraf se koi bhi jankari add mat karo.

    TRUSTED SOURCE:
    {trusted_source}

    USER QUESTION:
    {question}

    ANSWER:
    """
    
    # Yahan AI model (jaise Gemini ya GPT) ko prompt bheja jata hai
    # response = model.generate(prompt)
    return prompt # Main aapko dikha raha hoon ki prompt dikhta kaisa hai

# --- EXAMPLE USE ---

# 1. Hamara Sachha Data (Jo humne research se nikala)
my_data = "Bharat ne 2026 mein ek naya Space Station launch kiya hai jiska naam 'Vigyan-1' hai."

# 2. User ka sawal
user_q = "Bharat ke naye space station ka naam kya hai aur wo kab launch hua?"

# 3. AI ko sachai ke sath puchna
final_prompt = ask_ai_with_facts(user_q, my_data)

print(final_prompt)
