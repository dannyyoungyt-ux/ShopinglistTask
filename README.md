# ShopinglistTask
ShopinglistTask


import React, { useState, useEffect, useMemo, useCallback } from 'react';
// Firebase Imports
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from 'firebase/auth';
import {
  getFirestore, collection, query, onSnapshot,
  doc, setDoc, updateDoc, deleteDoc, addDoc,
  runTransaction, setLogLevel,
} from 'firebase/firestore';


// --- PURE UTILITY FUNCTIONS ---

/**
 * Retries a promise function with exponential backoff on failure.
 */
const withExponentialBackoff = async (fn, retries = 5, delay = 1000) => {
  for (let i = 0; i < retries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (i === retries - 1) {
        throw error;
      }
      const backoffDelay = delay * Math.pow(2, i) + Math.random() * 500;
      await new Promise(resolve => setTimeout(resolve, backoffDelay));
    }
  }
};

/**
 * Copies text to the clipboard using the recommended fallback method.
 */
const copyToClipboard = (text) => {
  const textarea = document.createElement('textarea');
  textarea.value = text;
  document.body.appendChild(textarea);
  textarea.select();
  document.execCommand('copy');
  document.body.removeChild(textarea);
};

/**
 * Calls the Gemini API for content generation.
 */
const callGeminiAPI = async (userQuery, systemPrompt, useGoogleSearch = false) => {
    const apiKey = ""; // Canvas environment provides the key if empty
    const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;

    const payload = {
        contents: [{ parts: [{ text: userQuery }] }],
        systemInstruction: { parts: [{ text: systemPrompt }] },
    };

    if (useGoogleSearch) {
        payload.tools = [{ "google_search": {} }];
    }

    const fetcher = () => fetch(apiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
    });

    try {
        const response = await withExponentialBackoff(fetcher);
        const result = await response.json();
        const text = result.candidates?.[0]?.content?.parts?.[0]?.text || "Sorry, I couldn't generate a response.";
        return text;
    } catch (error) {
        console.error("Gemini API call failed:", error);
        throw new Error("API call failed.");
    }
};
// -----------------------------------------------------------


// --- MAIN APP COMPONENT ---

const App = () => {
  // Global Firebase/Auth State
  const [app, setApp] = useState(null);
  const [db, setDb] = useState(null);
  const [auth, setAuth] = useState(null);
  const [userId, setUserId] = useState(null);
  const [isAuthReady, setIsAuthReady] = useState(false);

  // Application Data State
  const [listItems, setListItems] = useState([]);
  const [budgetLimit, setBudgetLimit] = useState(50.00); // Default budget
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  const [showBudgetModal, setShowBudgetModal] = useState(false);
  const [newItemName, setNewItemName] = useState('');
  const [newItemPrice, setNewItemPrice] = useState('');
  const [newItemQuantity, setNewItemQuantity] = useState('1');

  // Gemini API States
  const [uiMessage, setUiMessage] = useState(null);
  const [messageType, setMessageType] = useState('error'); // 'error' or 'success'
  const [isGeminiLoading, setIsGeminiLoading] = useState(false);
  const [showRecipeModal, setShowRecipeModal] = useState(false);
  const [recipeResult, setRecipeResult] = useState({ title: '', instructions: '' });

  // --- CONFIGURATION DEFAULTS ---
  const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
  const initialToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;
  
  let firebaseConfig = {};
  try {
      firebaseConfig = typeof __firebase_config !== 'undefined'
          ? JSON.parse(__firebase_config)
          : {};
  } catch (e) {
      console.error("Failed to parse Firebase config JSON:", e);
  }
  // ---------------------------------------------

  const getCollectionPath = (uid) =>
    `artifacts/${appId}/users/${uid}/shoppingList`;

  const getBudgetDocPath = (uid) =>
    `artifacts/${appId}/users/${uid}/settings/budget`;


  // 1. INITIALIZE FIREBASE & AUTH (Runs once with defensive delay)
  useEffect(() => {
    // CRITICAL FIX: Delay initialization slightly to let the environment stabilize
    const timeoutId = setTimeout(() => {
        if (Object.keys(firebaseConfig).length === 0) {
            console.error("Firebase config is empty. Cannot initialize.");
            setError("Configuration error: Firebase is not set up correctly.");
            setIsAuthReady(true);
            return;
        }
          
        try {
          setLogLevel('debug');

          if (!app) {
            const initializedApp = initializeApp(firebaseConfig);
            setApp(initializedApp);
            const initializedAuth = getAuth(initializedApp);
            setAuth(initializedAuth);
            const initializedDb = getFirestore(initializedApp);
            setDb(initializedDb);

            // Handle Authentication Listener
            const unsubscribe = onAuthStateChanged(initializedAuth, async (user) => {
              if (user) {
                setUserId(user.uid);
              } else {
                // Sign in anonymously if no existing user and no custom token
                await withExponentialBackoff(() => signInAnonymously(initializedAuth));
              }
              setIsAuthReady(true);
            });

            // Use custom token if available (MANDATORY instruction)
            if (initialToken) {
              withExponentialBackoff(() => signInWithCustomToken(initializedAuth, initialToken))
                .catch(err => {
                  console.error("Custom token sign in failed, signing in anonymously.", err);
                  withExponentialBackoff(() => signInAnonymously(initializedAuth));
                });
            }

            // Return the cleanup function for the listener
            return () => unsubscribe();
          }
        } catch (e) {
          console.error("Firebase Initialization Error:", e);
          setError("Failed to initialize the application. Check Firebase config.");
          setIsAuthReady(true); // Stop loading animation even on failure
        }
    }, 100); // Wait 100ms

    return () => clearTimeout(timeoutId); // Cleanup timeout
  }, [app, initialToken]); 

  // 2. FETCH DATA (LIST AND BUDGET) - Story 5: Persist Data
  useEffect(() => {
    // Only proceed if DB is ready AND we have a userId
    if (db && userId) {
      setLoading(true);

      // --- 2a. Fetch Shopping List Items ---
      const listQuery = query(collection(db, getCollectionPath(userId)));

      // Listen for list changes in real-time
      const unsubscribeList = onSnapshot(listQuery, (snapshot) => {
        const rawItems = snapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data(),
        }));
        // Ensure sorting is stable after data retrieval
        setListItems(rawItems.sort((a, b) => (a.order || 0) - (b.order || 0))); 
        setLoading(false);
      }, (err) => {
        console.error("List Snapshot Error:", err);
        setError("Failed to load shopping list in real-time.");
        setLoading(false);
      });

      // --- 2b. Fetch Budget Limit ---
      const budgetDocRef = doc(db, getBudgetDocPath(userId));
      const unsubscribeBudget = onSnapshot(budgetDocRef, (docSnap) => {
        if (docSnap.exists()) {
          setBudgetLimit(docSnap.data().limit || 50.00);
        } else {
          // If no budget doc exists, create a default one
          withExponentialBackoff(() => setDoc(budgetDocRef, { limit: 50.00 }, { merge: true }))
            .catch(err => console.error("Failed to set default budget:", err));
        }
      }, (err) => {
        console.error("Budget Snapshot Error:", err);
      });

      // Cleanup subscription
      return () => {
        unsubscribeList();
        unsubscribeBudget();
      };
    }
  }, [db, userId]); 

  // Derived State (Total Cost & Budget Check) - Story 7 & 8
  const { totalCost, isOverBudget, remainingItems } = useMemo(() => {
    let cost = 0;
    const remaining = [];
    
    listItems.forEach(item => {
      const price = parseFloat(item.price || 0);
      const quantity = parseInt(item.quantity || 1, 10);
      cost += (price * quantity);
      
      if (!item.completed) {
          remaining.push(item.name);
      }
    });

    return {
      totalCost: parseFloat(cost.toFixed(2)),
      isOverBudget: cost > budgetLimit,
      remainingItems: remaining,
    };
  }, [listItems, budgetLimit]);


  // --- GEMINI API ACTIONS ---
  
  // Feature 1: Healthier Swap Suggestion (LLM + Search Grounding)
  const handleSuggestSwap = useCallback(async (itemName) => {
      setIsGeminiLoading(true);
      setMessageType('success');
      setUiMessage(`Finding a healthier swap for ${itemName}...`);
      
      const systemPrompt = "You are a friendly and knowledgeable nutritionist focused on promoting healthy eating. Provide a single, specific food swap suggestion for the user's item, and concisely explain the nutritional benefit of the swap (e.g., lower sugar, higher fiber). Do not include any formatting like headers or lists. Keep the response to 2 sentences maximum.";
      const userQuery = `Suggest a healthier alternative for "${itemName}" and explain why it is better.`;
      
      try {
          const resultText = await callGeminiAPI(userQuery, systemPrompt, true);
          setMessageType('success');
          setUiMessage(resultText);
      } catch (e) {
          setMessageType('error');
          setUiMessage("Sorry, I couldn't get a healthy swap suggestion right now. (API failed)");
      } finally {
          setIsGeminiLoading(false);
      }
  }, []); 

  
  // Feature 2: Quick Recipe Idea (LLM)
  const handleGenerateRecipe = useCallback(async () => {
      if (remainingItems.length === 0) {
          setMessageType('error');
          setUiMessage("Your list is empty! Add some ingredients first before asking for a recipe.");
          return;
      }
      
      setIsGeminiLoading(true);
      setMessageType('success');
      setUiMessage("Generating a quick recipe idea based on your list...");
      
      const systemPrompt = "You are a creative, quick-thinking chef. Based on the ingredients provided, generate a creative and simple recipe idea. Give the recipe a fun name and provide brief, easy-to-follow instructions. The output MUST be formatted cleanly with the recipe title first, followed by a double newline, and then the instructions.";
      const userQuery = `Generate a simple, healthy recipe idea using these ingredients: ${remainingItems.join(', ')}.`;
      
      try {
          const resultText = await callGeminiAPI(userQuery, systemPrompt, false);
          
          const parts = resultText.split('\n\n');
          const title = parts[0].replace(/\*\*(.*)\*\*/g, '$1').trim() || "Creative Meal Idea"; 
          const instructions = parts.slice(1).join('\n\n').trim();
          
          setRecipeResult({ title, instructions });
          setShowRecipeModal(true);
          setUiMessage(null); 
      } catch (e) {
          setMessageType('error');
          setUiMessage("Sorry, I couldn't generate a recipe idea right now. (API failed)");
      } finally {
          setIsGeminiLoading(false);
      }
  }, [remainingItems]); 


  // --- FIRESTORE ACTIONS ---

  // Story 2: Add Items
  const handleAddItem = useCallback(async (e) => {
    e.preventDefault();
    if (!db || !userId || !newItemName.trim() || !newItemPrice) return;

    const name = newItemName.trim();
    const price = parseFloat(newItemPrice);
    const quantity = parseInt(newItemQuantity, 10);

    if (isNaN(price) || price <= 0 || isNaN(quantity) || quantity <= 0) {
      setMessageType('error');
      setUiMessage("Please enter a valid price (> £0.00) and quantity (> 0).");
      return;
    }

    try {
      // Find the next order index (max order + 1)
      const maxOrder = listItems.reduce((max, item) => Math.max(max, item.order || 0), 0);

      const newItem = {
        name,
        price,
        quantity,
        completed: false, // Story 4
        order: maxOrder + 1, // Story 6
        createdAt: Date.now(),
      };

      await withExponentialBackoff(() => addDoc(collection(db, getCollectionPath(userId)), newItem));
      
      setNewItemName('');
      setNewItemPrice('');
      setNewItemQuantity('1');

      setMessageType('success');
      setUiMessage(`Added "${name}" to the list.`);

    } catch (e) {
      console.error("Error adding document: ", e);
      setError("Failed to add item. Please try again.");
    }
  }, [db, userId, newItemName, newItemPrice, newItemQuantity, listItems]);

  // Story 3 & 4: Remove and Mark Off (Toggle Completed)
  const handleUpdateItem = useCallback(async (id, updates) => {
    if (!db || !userId) return;
    const itemRef = doc(db, getCollectionPath(userId), id);

    try {
      await withExponentialBackoff(() => updateDoc(itemRef, updates));
    } catch (e) {
      console.error("Error updating document: ", e);
      setError("Failed to update item.");
    }
  }, [db, userId]);

  const handleRemoveItem = useCallback(async (id) => {
    if (!db || !userId) return;
    const itemRef = doc(db, getCollectionPath(userId), id);

    try {
      await withExponentialBackoff(() => deleteDoc(itemRef));
    } catch (e) {
      console.error("Error removing document: ", e);
      setError("Failed to remove item.");
    }
  }, [db, userId]);

  // Story 6: Reorder Items (Using simple Up/Down buttons)
  const handleReorder = useCallback(async (itemId, direction) => {
    if (!db || !userId) return;

    const currentItem = listItems.find(i => i.id === itemId);
    if (!currentItem) return;

    const sortedItems = [...listItems].sort((a, b) => (a.order || 0) - (b.order || 0));
    const currentIndex = sortedItems.findIndex(i => i.id === itemId);

    let newIndex = currentIndex + direction; // direction is -1 (up) or +1 (down)

    // Check bounds
    if (newIndex < 0 || newIndex >= sortedItems.length) {
      return;
    }

    const swapItem = sortedItems[newIndex];
    if (!swapItem) return;

    // Use a transaction to ensure atomic update of two documents
    try {
      await withExponentialBackoff(() => runTransaction(db, async (transaction) => {
        const currentItemRef = doc(db, getCollectionPath(userId), currentItem.id);
        const swapItemRef = doc(db, getCollectionPath(userId), swapItem.id);

        // Swap the 'order' values
        transaction.update(currentItemRef, { order: swapItem.order });
        transaction.update(swapItemRef, { order: currentItem.order });
      }));
    } catch (e) {
      console.error("Transaction failed: ", e);
      setError("Failed to reorder items. Please try again.");
    }
  }, [db, userId, listItems]);

  // Story 8: Update Budget Limit
  const handleUpdateBudget = useCallback(async (newLimit) => {
    if (!db || !userId || isNaN(parseFloat(newLimit))) return;
    const limit = parseFloat(newLimit);

    try {
      const budgetRef = doc(db, getBudgetDocPath(userId));
      await withExponentialBackoff(() => setDoc(budgetRef, { limit }));
      setShowBudgetModal(false);
      setMessageType('success');
      setUiMessage(`Budget limit updated to £${limit.toFixed(2)}.`);
    } catch (e) {
      console.error("Error updating budget: ", e);
      setError("Failed to update budget limit.");
    }
  }, [db, userId]);


  // Story 9: Share List (Copy to Clipboard)
  const handleCopyList = () => {
    const listText = listItems.map(item => {
      const status = item.completed ? '[DONE]' : '[NEED]';
      const price = item.price ? item.price.toFixed(2) : '0.00';
      return `${status} ${item.quantity || 1} x ${item.name} (£${price} ea.)`;
    }).join('\n');

    const fullText = `--- Shopping List ---\nTotal Cost: £${totalCost.toFixed(2)}\nBudget: £${budgetLimit.toFixed(2)}\n\n${listText}`;

    copyToClipboard(fullText);
    setMessageType('success');
    setUiMessage("List copied to clipboard! Share it with your partner. 🎉");

    // Provide UI feedback
    const animateButton = (buttonId) => {
        const button = document.getElementById(buttonId);
        if (button) {
            const originalHTML = button.innerHTML;
            button.classList.remove('bg-purple-600', 'hover:bg-purple-700', 'shadow-lg');
            button.classList.add('bg-green-500', 'hover:bg-green-600', 'shadow-xl');
            const copiedText = buttonId === 'share-button-mobile' ? '' : 'Copied!';
            button.innerHTML = `
                <span class="flex items-center justify-center">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" viewBox="0 0 20 20" fill="currentColor">
                        <path fillRule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clipRule="evenodd" />
                    </svg>
                    ${copiedText}
                </span>
            `;
            if (buttonId !== 'share-button-mobile') {
                button.querySelector('svg').classList.add('mr-1');
            }

            setTimeout(() => {
                button.innerHTML = originalHTML;
                button.classList.remove('bg-green-500', 'hover:bg-green-600', 'shadow-xl');
                button.classList.add('bg-purple-600', 'hover:bg-purple-700', 'shadow-lg');
            }, 2000);
        }
    };

    animateButton('share-button');
    animateButton('share-button-mobile');
  };


  // --- UI COMPONENTS ---

  const RecipeModal = () => (
      <div className="fixed inset-0 bg-gray-900 bg-opacity-75 flex items-center justify-center z-50 p-4">
          <div className="bg-white p-6 rounded-xl shadow-2xl w-full max-w-lg max-h-[90vh] overflow-y-auto">
              <h3 className="text-2xl font-bold mb-3 text-purple-700 flex items-center">
                  <span className="mr-2">✨</span> {recipeResult.title}
              </h3>
              <p className="text-sm text-gray-500 mb-4 border-b pb-3">A recipe idea generated from your list of **{remainingItems.length}** ingredients!</p>
              <div className="whitespace-pre-wrap text-gray-700 leading-relaxed">
                  {recipeResult.instructions}
              </div>
              <div className="flex justify-end mt-6">
                  <button
                      onClick={() => setShowRecipeModal(false)}
                      className="px-4 py-2 text-sm font-medium text-white bg-purple-600 rounded-lg hover:bg-purple-700 transition"
                  >
                      Close
                  </button>
              </div>
          </div>
      </div>
  );

  const MessageToast = () => {
    useEffect(() => {
      if (uiMessage) {
        const timer = setTimeout(() => {
          setUiMessage(null);
        }, isGeminiLoading ? 10000 : 4000); // Keep loading message longer
        return () => clearTimeout(timer);
      }
    }, [uiMessage, isGeminiLoading]);

    if (!uiMessage) return null;

    const bgColor = messageType === 'error' ? 'bg-red-500' : 'bg-green-500';

    return (
      <div className="fixed top-4 left-1/2 transform -translate-x-1/2 z-50 transition-all duration-300">
        <div className={`p-4 rounded-xl shadow-2xl text-white font-medium flex items-center space-x-2 ${bgColor}`}>
          {isGeminiLoading && (
              <div className="animate-spin rounded-full h-5 w-5 border-b-2 border-white"></div>
          )}
          {messageType === 'error' && !isGeminiLoading && (
            <svg xmlns="http://www.w3.org/2000/svg" className="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth={2}>
                <path strokeLinecap="round" strokeLinejoin="round" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
            </svg>
          )}
          {messageType === 'success' && !isGeminiLoading && (
            <svg xmlns="http://www.w3.org/2000/svg" className="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth={2}>
                <path strokeLinecap="round" strokeLinejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
          )}
          <span>{uiMessage}</span>
        </div>
      </div>
    );
  };

  const BudgetModal = () => {
    const [tempLimit, setTempLimit] = useState(budgetLimit.toFixed(2));

    return (
      <div className="fixed inset-0 bg-gray-900 bg-opacity-75 flex items-center justify-center z-50 p-4">
        <div className="bg-white p-6 rounded-xl shadow-2xl w-full max-w-sm">
          <h3 className="text-xl font-bold mb-4 text-gray-800">Set Spending Limit</h3>
          <p className="text-sm text-gray-600 mb-4">Story 8: Set a maximum budget for your shop.</p>
          <div className="flex items-center space-x-2 mb-6 border border-gray-300 rounded-lg p-3">
            <span className="text-xl font-semibold text-gray-600">£</span>
            <input
              type="number"
              value={tempLimit}
              onChange={(e) => setTempLimit(e.target.value)}
              step="0.01"
              min="0"
              className="flex-grow text-lg font-mono p-0 border-none focus:ring-0 text-gray-800"
              placeholder="e.g. 50.00"
            />
          </div>
          <div className="flex justify-end space-x-3">
            <button
              onClick={() => setShowBudgetModal(false)}
              className="px-4 py-2 text-sm font-medium text-gray-600 bg-gray-200 rounded-lg hover:bg-gray-300 transition"
            >
              Cancel
            </button>
            <button
              onClick={() => handleUpdateBudget(tempLimit)}
              className="px-4 py-2 text-sm font-medium text-white bg-purple-600 rounded-lg hover:bg-purple-700 transition"
            >
              Save Budget
            </button>
          </div>
        </div>
      </div>
    );
  };

  const ItemCard = ({ item, index, isFirst, isLast, handleUpdateItem, handleRemoveItem, handleReorder, handleSuggestSwap, isGeminiLoading }) => {
    
    // 1. Ensure values are non-NaN/non-null before using them.
    const numericPrice = parseFloat(item.price);
    const numericQuantity = parseInt(item.quantity, 10);

    const safePrice = isNaN(numericPrice) || numericPrice <= 0 ? 0.00 : numericPrice;
    const safeQuantity = isNaN(numericQuantity) || numericQuantity <= 0 ? 1 : numericQuantity;

    // 2. Initialize internal state variables using the safe, clean values.
    const [tempPrice, setTempPrice] = useState(safePrice.toFixed(2));
    const [tempQuantity, setTempQuantity] = useState(safeQuantity.toString());

    // Toggle completion (Story 4)
    const toggleCompleted = () => handleUpdateItem(item.id, { completed: !item.completed });

    // Handles saving edits to price or quantity
    const saveEdit = async (field, tempValue) => {
        let updateValue = {};

        if (field === 'price') {
            const price = parseFloat(tempValue);
            if (!isNaN(price) && price > 0) {
                updateValue = { price: price };
            } else {
                setMessageType('error');
                setUiMessage("Price must be a valid number greater than zero.");
                setTempPrice(safePrice.toFixed(2)); // Revert to current prop value
                return;
            }
        } else if (field === 'quantity') {
            const quantity = parseInt(tempValue, 10);
            if (!isNaN(quantity) && quantity > 0) {
                updateValue = { quantity: quantity };
            } else {
                setMessageType('error');
                setUiMessage("Quantity must be a valid number greater than zero.");
                setTempQuantity(safeQuantity.toString()); // Revert to current prop value
                return;
            }
        }

        if (Object.keys(updateValue).length > 0) {
            await handleUpdateItem(item.id, updateValue);
        }
    };

    // Card styling
    const itemClasses = item.completed
      ? "bg-green-50/70 border-l-green-400 opacity-70"
      : "bg-white hover:shadow-lg border-l-purple-600";

    const textClasses = item.completed
      ? "text-gray-500 line-through"
      : "text-gray-800";

    const totalItemCost = (safePrice * safeQuantity).toFixed(2); // Use safe values for display

    return (
      <div className={`flex flex-col sm:flex-row items-start sm:items-center p-4 border rounded-xl shadow-md transition duration-200 ease-in-out border-l-4 ${itemClasses}`}>
        
        {/* Main Content (Checkbox, Name, Price/Qty) */}
        <div className="flex-grow flex items-start sm:items-center min-w-0 w-full sm:w-auto mb-2 sm:mb-0">
            {/* Left Side: Checkbox & Name */}
            <div className="flex-shrink-0 mr-4 mt-1 sm:mt-0">
                <input
                    type="checkbox"
                    checked={item.completed}
                    onChange={toggleCompleted}
                    className="w-5 h-5 text-purple-600 bg-gray-100 border-gray-300 rounded focus:ring-purple-500 cursor-pointer"
                    aria-label={`Mark ${item.name} as purchased`}
                />
            </div>

            <div className="flex-grow min-w-0">
                <p className={`font-semibold text-lg truncate ${textClasses}`} title={item.name}>
                    {item.name}
                </p>
                <div className="flex items-center space-x-3 text-sm font-mono mt-1">
                    {/* Price Input */}
                    <div className={`flex items-center transition-colors ${item.completed ? 'text-gray-400' : 'text-purple-600'}`}>
                        <span className="font-semibold">£</span>
                        <input
                            type="number"
                            value={tempPrice}
                            onChange={(e) => setTempPrice(e.target.value)}
                            onBlur={() => saveEdit('price', tempPrice)}
                            onFocus={() => setTempPrice(safePrice.toFixed(2))}
                            onKeyDown={(e) => e.key === 'Enter' && saveEdit('price', tempPrice)}
                            step="0.01"
                            min="0.01"
                            className={`w-16 p-0 border-b-2 bg-transparent text-right focus:ring-0 border-transparent hover:border-gray-200 disabled:bg-transparent`}
                            disabled={item.completed}
                        />
                    </div>
                    <span className="text-gray-400">×</span>
                    {/* Quantity Input */}
                    <input
                        type="number"
                        value={tempQuantity}
                        onChange={(e) => setTempQuantity(e.target.value)}
                        onBlur={() => saveEdit('quantity', tempQuantity)}
                        onFocus={() => setTempQuantity(safeQuantity.toString())}
                        onKeyDown={(e) => e.key === 'Enter' && saveEdit('quantity', tempQuantity)}
                        min="1"
                        className={`w-10 p-0 border-b-2 bg-transparent text-center focus:ring-0 border-transparent hover:border-gray-200 disabled:bg-transparent`}
                        disabled={item.completed}
                    />
                    <span className="text-gray-400"> = £{totalItemCost}</span>
                </div>
            </div>
        </div>
        
        {/* Actions (Gemini, Reorder, Delete) */}
        <div className="flex flex-col sm:flex-row sm:items-center space-y-2 sm:space-y-0 sm:space-x-3 mt-3 sm:mt-0 ml-0 sm:ml-4">
            
            {/* Gemini Feature 1: Suggest Swap */}
            <button
                onClick={() => handleSuggestSwap(item.name)}
                disabled={isGeminiLoading || item.completed}
                className={`flex items-center justify-center px-3 py-1.5 text-xs font-semibold rounded-lg transition ${isGeminiLoading || item.completed ? 'bg-gray-300 text-gray-600 cursor-not-allowed' : 'bg-pink-500 text-white hover:bg-pink-600 shadow-md'}`}
                title="Suggest a Healthier Swap using Gemini (LLM + Search)"
            >
                {isGeminiLoading ? (
                    <>
                        <div className="animate-spin rounded-full h-4 w-4 border-b-2 border-white mr-2"></div>
                        Swapping...
                    </>
                ) : (
                    <>
                        ✨ Healthier Swap
                    </>
                )}
            </button>
            
            {/* Reorder & Delete Buttons */}
            <div className="flex items-center space-x-2">
                {/* Reorder Buttons (Story 6) */}
                <div className="flex flex-col space-y-1">
                    <button
                        onClick={() => handleReorder(item.id, -1)}
                        disabled={isFirst || item.completed}
                        className={`p-1 rounded-full ${isFirst || item.completed ? 'text-gray-300 cursor-not-allowed' : 'text-purple-600 hover:bg-purple-100'}`}
                        title="Move Up"
                        aria-label="Move item up in the list"
                    >
                        <svg xmlns="http://www.w3.org/2000/svg" className="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth={2}>
                            <path strokeLinecap="round" strokeLinejoin="round" d="M5 15l7-7 7 7" />
                        </svg>
                    </button>
                    <button
                        onClick={() => handleReorder(item.id, 1)}
                        disabled={isLast || item.completed}
                        className={`p-1 rounded-full ${isLast || item.completed ? 'text-gray-300 cursor-not-allowed' : 'text-purple-600 hover:bg-purple-100'}`}
                        title="Move Down"
                        aria-label="Move item down in the list"
                    >
                        <svg xmlns="http://www.w3.org/2000/svg" className="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth={2}>
                            <path strokeLinecap="round" strokeLinejoin="round" d="M19 9l-7 7-7-7" />
                        </svg>
                    </button>
                </div>
                {/* Delete Button (Story 3) */}
                <button
                    onClick={() => handleRemoveItem(item.id)}
                    className="p-2 ml-2 rounded-full text-red-500 hover:bg-red-100 transition"
                    title="Remove Item"
                    aria-label={`Remove ${item.name} from the list`}
                >
                    <svg xmlns="http://www.w3.org/2000/svg" className="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth={2}>
                        <path strokeLinecap="round" strokeLinejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                    </svg>
                </button>
            </div>
        </div>
      </div>
    );
  };

  if (error) {
    return (
      <div className="p-8 text-center bg-red-100 text-red-700 rounded-xl m-4 max-w-lg mx-auto">
        <h2 className="text-xl font-bold">Application Error</h2>
        <p className="mt-2">{error}</p>
        <p className="text-sm mt-4">Please check the console for details.</p>
      </div>
    );
  }

  if (!isAuthReady || loading) {
    return (
      <div className="flex items-center justify-center min-h-screen bg-gray-50">
        <div className="flex flex-col items-center p-8 bg-white rounded-xl shadow-lg">
          <div className="animate-spin rounded-full h-10 w-10 border-b-2 border-purple-500"></div>
          <p className="mt-4 text-gray-600">Loading Shopping List...</p>
          <p className="mt-1 text-xs text-gray-400">Securing your session (Story 10)</p>
        </div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-gray-50 font-sans">
      {showBudgetModal && <BudgetModal />}
      {showRecipeModal && <RecipeModal />}
      <MessageToast /> 

      {/* Header & Budget Tracker */}
      <header className="sticky top-0 z-10 bg-white border-b border-gray-100 shadow-sm">
        <div className="max-w-3xl mx-auto p-4 flex items-center justify-between">
          <h1 className="text-2xl font-extrabold text-purple-700 flex items-center">
            <svg xmlns="http://www.w3.org/2000/svg" className="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth={2}>
              <path strokeLinecap="round" strokeLinejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
            Healthy Shop List
          </h1>

          {/* Budget Display (Story 7 & 8) */}
          <div className="flex items-center space-x-3">
            <div
              className={`p-2 rounded-lg text-white font-bold transition duration-300 ${isOverBudget ? 'bg-red-500 shadow-lg shadow-red-200 animate-pulse' : 'bg-purple-600'}`}
              title={isOverBudget ? "Warning: Over Budget Limit!" : "Shop Total"}
            >
              <span className="text-xs block opacity-80">TOTAL COST</span>
              £{totalCost.toFixed(2)}
            </div>
            <button
              onClick={() => setShowBudgetModal(true)}
              className={`p-2 rounded-lg text-sm transition-all duration-300 font-medium ${isOverBudget ? 'bg-red-100 text-red-600 hover:bg-red-200' : 'bg-purple-100 text-purple-700 hover:bg-purple-200'}`}
              title="Set Budget Limit (Story 8)"
            >
              <span className="hidden sm:inline">Limit: </span>
              <span className="font-mono">£{budgetLimit.toFixed(2)}</span>
            </button>
            <button
              id="share-button"
              onClick={handleCopyList}
              className="p-3 text-white bg-purple-600 rounded-lg shadow-lg hover:bg-purple-700 transition hidden sm:block"
              title="Copy List to Clipboard (Story 9)"
            >
                <svg xmlns="http://www.w3.org/2000/svg" className="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth={2}>
                    <path strokeLinecap="round" strokeLinejoin="round" d="M8 7H5a2 2 0 00-2 2v9a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2h-3m-4 5h-4m4 0l-2 2m2-2l2 2" />
                </svg>
            </button>
          </div>
        </div>
        <div className="text-xs text-center text-gray-400 p-1">
             <span title="The User ID is critical for multi-user data isolation (Story 10).">User ID: <span className="font-mono">{userId}</span></span>
        </div>
      </header>

      <main className="max-w-3xl mx-auto p-4">

        {/* Add Item Form (Story 2) */}
        <form onSubmit={handleAddItem} className="mb-8 p-5 bg-white rounded-xl shadow-lg border border-gray-200">
          <h2 className="text-xl font-bold mb-4 text-gray-800">Add New Item</h2>
          <div className="grid grid-cols-1 sm:grid-cols-5 gap-3">
            <input
              type="text"
              value={newItemName}
              onChange={(e) => setNewItemName(e.target.value)}
              placeholder="e.g., Organic Bananas"
              required
              className="col-span-1 sm:col-span-2 p-3 border border-gray-300 rounded-lg focus:ring-purple-500 focus:border-purple-500 text-gray-700"
              aria-label="Item name"
            />
            <div className="flex items-center col-span-1 sm:col-span-1 border border-gray-300 rounded-lg overflow-hidden">
                <span className="bg-gray-100 p-3 text-gray-500 font-medium">£</span>
                <input
                    type="number"
                    value={newItemPrice}
                    onChange={(e) => setNewItemPrice(e.target.value)}
                    placeholder="Price"
                    step="0.01"
                    min="0.01"
                    required
                    className="w-full p-3 border-none focus:ring-0 text-gray-700"
                    aria-label="Item price"
                />
            </div>
            <input
                type="number"
                value={newItemQuantity}
                onChange={(e) => setNewItemQuantity(e.target.value)}
                placeholder="Qty"
                min="1"
                required
                className="col-span-1 sm:col-span-1 p-3 border border-gray-300 rounded-lg focus:ring-purple-500 focus:border-purple-500 text-gray-700"
                aria-label="Item quantity"
            />

            <button
              type="submit"
              className="col-span-1 sm:col-span-1 p-3 bg-purple-600 text-white font-semibold rounded-lg hover:bg-purple-700 transition shadow-md shadow-purple-200"
            >
              Add
            </button>
          </div>
        </form>

        {/* Gemini Feature 2: Recipe Generator Button */}
        <div className="mb-8 flex justify-center">
            <button
                onClick={handleGenerateRecipe}
                disabled={isGeminiLoading || listItems.length === 0}
                className={`flex items-center px-6 py-3 text-sm font-bold rounded-full transition shadow-xl ${isGeminiLoading ? 'bg-gray-300 text-gray-600 cursor-not-allowed' : 'bg-green-500 text-white hover:bg-green-600'}`}
                title="Generate a Recipe based on items remaining on your list."
            >
                {isGeminiLoading ? (
                    <>
                        <div className="animate-spin rounded-full h-4 w-4 border-b-2 border-white mr-2"></div>
                        Generating Recipe...
                    </>
                ) : (
                    <>
                        ✨ Get Recipe Idea for {remainingItems.length} Items
                    </>
                )}
            </button>
        </div>


        {/* Shopping List (Story 1) */}
        <div className="space-y-4">
          <h2 className="text-2xl font-extrabold text-gray-800 mb-4 border-b pb-2 border-gray-200">
            Shopping List
            <span className="text-base font-normal text-gray-500 ml-2">({listItems.length} items)</span>
          </h2>
          {listItems.length === 0 ? (
            <div className="text-center p-10 bg-white rounded-xl text-gray-500 border-dashed border-2">
              Your list is empty. Add some healthy groceries!
            </div>
          ) : (
            listItems.map((item, index) => (
              <ItemCard
                key={item.id}
                item={item}
                index={index}
                isFirst={index === 0}
                isLast={index === listItems.length - 1}
                handleUpdateItem={handleUpdateItem}
                handleRemoveItem={handleRemoveItem}
                handleReorder={handleReorder}
                handleSuggestSwap={handleSuggestSwap}
                isGeminiLoading={isGeminiLoading}
              />
            ))
          )}
        </div>
      </main>

      {/* Mobile Share Button */}
      <div className="sm:hidden fixed bottom-4 right-4 z-20">
        <button
          id="share-button-mobile"
          onClick={handleCopyList}
          className="p-4 text-white bg-purple-600 rounded-full shadow-xl hover:bg-purple-700 transition"
          title="Copy List to Clipboard (Story 9)"
        >
          <svg xmlns="http://www.w3.org/2000/svg" className="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth={2}>
            <path strokeLinecap="round" strokeLinejoin="round" d="M8 7H5a2 2 0 00-2 2v9a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2h-3m-4 5h-4m4 0l-2 2m2-2l2 2" />
          </svg>
        </button>
      </div>

    </div>
  );
};

export default App;
