# customer-review-insights
from textblob import TextBlob
from collections import Counter

def analyze_reviews(reviews):
    positive_points = []
    negative_points = []

    for review in reviews:
        sentiment = TextBlob(review).sentiment.polarity
        if sentiment > 0:
            positive_points.append(review)
        elif sentiment < 0:
            negative_points.append(review)

    # Extract most common words
    def extract_keywords(texts):
        words = []
        for txt in texts:
            words.extend(txt.lower().split())
        common = Counter(words).most_common(5)
        return [w for w, _ in common]

    praise = extract_keywords(positive_points)
    complaints = extract_keywords(negative_points)

    # Actionable summary
    summary = {
        "Positive Highlights": praise if praise else ["No major praise found"],
        "Common Complaints": complaints if complaints else ["No major complaints found"],
        "Suggested Actions": [f"Improve {word}" for word in complaints] if complaints else ["Keep up the good work!"],
        "Mediator Fee": f"${len(negative_points) * 10}"  # $10 per bad review
    }

    return summary

if _name_ == "_main_":
    print("Enter customer reviews (type 'done' to finish):")
    reviews = []
    while True:
        review = input("> ")
        if review.lower() == "done":
            break
        reviews.append(review)

    result = analyze_reviews(reviews)
    from textblob import TextBlob
from collections import Counter
import re

def analyze_reviews(reviews):
    positive_points = []
    negative_points = []

    for review in reviews:
        sentiment = TextBlob(review).sentiment.polarity
        if sentiment > 0:
            positive_points.append(review)
        elif sentiment < 0:
            negative_points.append(review)

    # Extract common keywords (ignoring very short/common words)
    def extract_keywords(texts):
        words = []
        for txt in texts:
            txt = re.sub(r'[^\w\s]', '', txt)  # remove punctuation
            words.extend(txt.lower().split())
        stopwords = {"the", "is", "was", "and", "to", "of", "a", "very", "in", "on", "for"}
        filtered = [w for w in words if len(w) > 2 and w not in stopwords]
        common = Counter(filtered).most_common(5)
        return [w for w, _ in common]

    praise = extract_keywords(positive_points)
    complaints = extract_keywords(negative_points)

    # Actionable summary
    summary = {
        "Positive Highlights": praise if praise else ["No major praise found"],
        "Common Complaints": complaints if complaints else ["No major complaints found"],
        "Suggested Actions": [f"Improve {word}" for word in complaints] if complaints else ["Keep up the good work!"],
        "Mediator Fee": f"${len(negative_points) * 10}"  # $10 per bad review
    }

    return summary

if _name_ == "_main_":
    print("Enter customer reviews (type 'done' to finish):")
    reviews = []
    while True:
        review = input("> ")
        if review.lower() == "done":
            break
        if review.strip():
            reviews.append(review)

    result = analyze_reviews(reviews)

    print("\n--- Analysis Report ---")
    for k, v in result.items():
        print(f"{k}: {', '.join(v) if isinstance(v, list) else v}")
        Enter customer reviews (type 'done' to finish):
> Delivery was very late and package damaged
> Excellent service and polite staff
> Product quality is poor
> done

--- Analysis Report ---
Positive Highlights: excellent, service, polite, staff
Common Complaints: delivery, late, package, damaged, poor
Suggested Actions: Improve delivery, Improve late, Improve package, Improve damaged, Improve poor
Mediator Fee: $20
from textblob import TextBlob
from collections import Counter
import re

def analyze_reviews(reviews):
    """
    Analyzes a list of customer reviews to find common positive and negative points.
    
    Args:
        reviews (list): A list of strings, where each string is a customer review.
        
    Returns:
        dict: A dictionary containing the analysis summary.
    """
    positive_points = []
    negative_points = []

    # Separate reviews into positive and negative based on sentiment
    for review in reviews:
        sentiment = TextBlob(review).sentiment.polarity
        if sentiment > 0:
            positive_points.append(review)
        elif sentiment < 0:
            negative_points.append(review)

    # A nested helper function to extract keywords from a list of texts
    def extract_keywords(texts):
        words = []
        for txt in texts:
            # Remove punctuation and normalize to lowercase
            txt = re.sub(r'[^\w\s]', '', txt)
            words.extend(txt.lower().split())
            
        stopwords = {"the", "is", "was", "and", "to", "of", "a", "very", "in", "on", "for", "it", "with", "but"}
        filtered = [w for w in words if len(w) > 2 and w not in stopwords]
        common = Counter(filtered).most_common(5)
        return [w for w, _ in common]

    praise = extract_keywords(positive_points)
    complaints = extract_keywords(negative_points)

    # Create the final summary dictionary
    summary = {
        "Positive Highlights": praise if praise else ["No major praise found"],
        "Common Complaints": complaints if complaints else ["No major complaints found"],
        "Suggested Actions": [f"Improve {word}" for word in complaints] if complaints else ["Keep up the good work!"],
        "Mediator Fee": f"${len(negative_points) * 10}"  # $10 per bad review
    }

    return summary

if _name_ == "_main_":
    print("Welcome to the Review Analyzer. Enter customer reviews one by one.")
    print("Type 'done' and press Enter when you are finished.")
    
    reviews = []
    while True:
        review = input("> ")
        if review.lower() == "done":
            break
        if review.strip():  # Ensure the review is not just whitespace
            reviews.append(review)

    if not reviews:
        print("\nNo reviews were entered. Exiting program.")
    else:
        result = analyze_reviews(reviews)

        print("\n--- Analysis Report ---")
        for k, v in result.items():
            print(f"{k}: {', '.join(v) if isinstance(v, list) else v}")

    print("\n--- Analysis Report ---")
    for k, v in result.items():
        print(f"{k}: {v}")
