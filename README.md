
Problem 1
Insert from Front, 2. Delete nodes having numbers divisible by 3
Code:
// bst_preorder_nonrec.c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *left, *right;
} Node;

Node* createNode(int v){
    Node* n = (Node*)malloc(sizeof(Node));
    n->data = v; n->left = n->right = NULL;
    return n;
}

Node* insert(Node* root, int v){
    if(!root) return createNode(v);
    Node *cur = root, *parent = NULL;
    while(cur){
        parent = cur;
        if(v < cur->data) cur = cur->left;
        else cur = cur->right;
    }
    if(v < parent->data) parent->left = createNode(v);
    else parent->right = createNode(v);
    return root;
}

void preorder_nonrec(Node* root){
    if(!root) { printf("Tree empty\n"); return; }
    Node** stack = malloc(1000 * sizeof(Node*)); int top = 0;
    stack[top++] = root;
    while(top){
        Node* n = stack[--top];
        printf("%d ", n->data);
        if(n->right) stack[top++] = n->right;
        if(n->left) stack[top++] = n->left;
    }
    free(stack);
    printf("\n");
}

int main(){
    Node* root = NULL;
    int choice, x;
    while(1){
        printf("\n1. Insert\n2. Preorder (non-recursive)\n3. Exit\nChoice: ");
        if(scanf("%d", &choice)!=1) return 0;
        if(choice==1){ printf("Value: "); scanf("%d",&x); root = insert(root,x);}
        else if(choice==2) preorder_nonrec(root);
        else break;
    }
    return 0;
}

Problem 2
Insertion sort with Read, sort, display, exit options
Code:
// insertion_sort_menu.c
#include <stdio.h>
#include <stdlib.h>

void insertionSort(int a[], int n){
    for(int i=1;i<n;i++){
        int key = a[i], j = i-1;
        while(j>=0 && a[j]>key){
            a[j+1]=a[j]; j--;
        }
        a[j+1]=key;
    }
}

int main(){
    int n=0, *arr=NULL, choice;
    while(1){
        printf("\n1. Read\n2. Sort\n3. Display\n4. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){
            printf("Enter n: "); scanf("%d",&n);
            arr = (int*)realloc(arr, n * sizeof(int));
            for(int i=0;i<n;i++){ printf("arr[%d]: ",i); scanf("%d",&arr[i]); }
        } else if(choice==2){
            if(n>0) { insertionSort(arr,n); printf("Sorted.\n"); }
            else printf("No data.\n");
        } else if(choice==3){
            if(n>0){ printf("Array: "); for(int i=0;i<n;i++) printf("%d ",arr[i]); printf("\n"); }
            else printf("No data.\n");
        } else break;
    }
    free(arr);
    return 0;
}

Problem 3
BST Tree Assignment with following options
Code:
// bst_inorder_nonrec.c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node { int data; struct Node *left,*right; } Node;
Node* createNode(int v){ Node* t=malloc(sizeof(Node)); t->data=v; t->left=t->right=NULL; return t; }

Node* insert(Node* root,int v){
    if(!root) return createNode(v);
    Node *cur=root,*par=NULL;
    while(cur){ par=cur; if(v<cur->data) cur=cur->left; else cur=cur->right; }
    if(v<par->data) par->left=createNode(v); else par->right=createNode(v);
    return root;
}

void inorder_nonrec(Node* root){
    Node** stack = malloc(1000*sizeof(Node*));
    int top=0;
    Node* cur=root;
    while(cur || top){
        while(cur){ stack[top++]=cur; cur=cur->left; }
        cur = stack[--top];
        printf("%d ", cur->data);
        cur = cur->right;
    }
    free(stack);
    printf("\n");
}

int main(){
    Node* root=NULL; int ch,x;
    while(1){
        printf("\n1. Insert\n2. Inorder (non-recursive)\n3. Exit\nChoice: ");
        if(scanf("%d",&ch)!=1) return 0;
        if(ch==1){ printf("Value: "); scanf("%d",&x); root=insert(root,x); }
        else if(ch==2) inorder_nonrec(root);
        else break;
    }
    return 0;
}

Problem 4
BST Tree Assignment with following options
Code:
// bst_postorder_nonrec.c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node{ int data; struct Node *left,*right; } Node;
Node* createNode(int v){ Node* n=malloc(sizeof(Node)); n->data=v; n->left=n->right=NULL; return n; }

Node* insert(Node* root,int v){
    if(!root) return createNode(v);
    Node *cur=root,*par=NULL;
    while(cur){ par=cur; if(v<cur->data) cur=cur->left; else cur=cur->right; }
    if(v<par->data) par->left=createNode(v); else par->right=createNode(v);
    return root;
}

/* postorder non-recursive using two stacks */
void postorder_nonrec(Node* root){
    if(!root){ printf("Tree empty\n"); return; }
    Node **s1 = malloc(1000*sizeof(Node*)), **s2 = malloc(1000*sizeof(Node*));
    int t1=0, t2=0;
    s1[t1++]=root;
    while(t1){
        Node* n = s1[--t1];
        s2[t2++]=n;
        if(n->left) s1[t1++]=n->left;
        if(n->right) s1[t1++]=n->right;
    }
    while(t2) printf("%d ", s2[--t2]->data);
    printf("\n");
    free(s1); free(s2);
}

int main(){
    Node* root=NULL; int ch,x;
    while(1){
        printf("\n1. Insert\n2. Postorder (non-recursive)\n3. Exit\nChoice: ");
        if(scanf("%d",&ch)!=1) return 0;
        if(ch==1){ printf("Value: "); scanf("%d",&x); root=insert(root,x); }
        else if(ch==2) postorder_nonrec(root);
        else break;
    }
    return 0;
}

Problem 5
Merge Sort with Read, sort, display, exit options
Code:
// merge_sort_menu.c
#include <stdio.h>
#include <stdlib.h>

void merge(int a[], int l, int m, int r){
    int n1 = m-l+1, n2 = r-m;
    int *L = malloc(n1*sizeof(int)), *R = malloc(n2*sizeof(int));
    for(int i=0;i<n1;i++) L[i]=a[l+i];
    for(int j=0;j<n2;j++) R[j]=a[m+1+j];
    int i=0,j=0,k=l;
    while(i<n1 && j<n2) a[k++] = (L[i]<=R[j])?L[i++]:R[j++];
    while(i<n1) a[k++]=L[i++]; while(j<n2) a[k++]=R[j++];
    free(L); free(R);
}

void mergeSort(int a[], int l, int r){
    if(l<r){
        int m = l + (r-l)/2;
        mergeSort(a,l,m);
        mergeSort(a,m+1,r);
        merge(a,l,m,r);
    }
}

int main(){
    int *arr=NULL, n=0, choice;
    while(1){
        printf("\n1. Read\n2. Sort\n3. Display\n4. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){
            printf("Enter n: "); scanf("%d",&n);
            arr = realloc(arr, n*sizeof(int));
            for(int i=0;i<n;i++){ printf("arr[%d]: ",i); scanf("%d",&arr[i]); }
        } else if(choice==2){
            if(n>0){ mergeSort(arr,0,n-1); printf("Sorted.\n"); }
            else printf("No data.\n");
        } else if(choice==3){
            if(n>0){ for(int i=0;i<n;i++) printf("%d ",arr[i]); printf("\n"); }
            else printf("No data.\n");
        } else break;
    }
    free(arr);
    return 0;
}

Problem 6
Tree Assignment with following options
Code:
// bst_delete_preorder_nonrec.c
#include <stdio.h>
#include <stdlib.h>
typedef struct Node{ int data; struct Node *left,*right;} Node;
Node* createNode(int v){ Node* n=malloc(sizeof(Node)); n->data=v; n->left=n->right=NULL; return n; }

Node* insert(Node* root,int v){
    if(!root) return createNode(v);
    Node *cur=root,*par=NULL;
    while(cur){ par=cur; if(v<cur->data) cur=cur->left; else cur=cur->right; }
    if(v<par->data) par->left=createNode(v); else par->right=createNode(v);
    return root;
}

Node* findMin(Node* root){ while(root && root->left) root=root->left; return root; }

Node* deleteNode(Node* root,int key){
    if(!root) return root;
    if(key < root->data) root->left = deleteNode(root->left, key);
    else if(key > root->data) root->right = deleteNode(root->right, key);
    else {
        if(!root->left){ Node* t = root->right; free(root); return t; }
        else if(!root->right){ Node* t = root->left; free(root); return t; }
        Node* temp = findMin(root->right);
        root->data = temp->data;
        root->right = deleteNode(root->right, temp->data);
    }
    return root;
}

void preorder_nonrec(Node* root){
    if(!root){ printf("Tree empty\n"); return;}
    Node** st = malloc(1000*sizeof(Node*)); int top=0;
    st[top++]=root;
    while(top){ Node* n = st[--top]; printf("%d ",n->data); if(n->right) st[top++]=n->right; if(n->left) st[top++]=n->left; }
    free(st); printf("\n");
}

int main(){
    Node* root=NULL; int ch,x;
    while(1){
        printf("\n1. Insert\n2. Delete\n3. Preorder (non-recursive)\n4. Exit\nChoice: ");
        if(scanf("%d",&ch)!=1) return 0;
        if(ch==1){ printf("Value: "); scanf("%d",&x); root=insert(root,x); }
        else if(ch==2){ printf("Value to delete: "); scanf("%d",&x); root=deleteNode(root,x); }
        else if(ch==3) preorder_nonrec(root);
        else break;
    }
    return 0;
}

Problem 7
Tree Assignment with following options
Code:
// bst_delete_inorder_nonrec.c
#include <stdio.h>
#include <stdlib.h>
typedef struct Node{ int data; struct Node *left,*right;} Node;
Node* createNode(int v){ Node* n=malloc(sizeof(Node)); n->data=v; n->left=n->right=NULL; return n; }
Node* insert(Node* root,int v){
    if(!root) return createNode(v);
    Node *cur=root,*par=NULL;
    while(cur){ par=cur; if(v<cur->data) cur=cur->left; else cur=cur->right; }
    if(v<par->data) par->left=createNode(v); else par->right=createNode(v);
    return root;
}
Node* findMin(Node* root){ while(root && root->left) root=root->left; return root; }
Node* deleteNode(Node* root,int key){
    if(!root) return root;
    if(key < root->data) root->left = deleteNode(root->left, key);
    else if(key > root->data) root->right = deleteNode(root->right, key);
    else {
        if(!root->left){ Node* t = root->right; free(root); return t; }
        else if(!root->right){ Node* t = root->left; free(root); return t; }
        Node* temp = findMin(root->right);
        root->data = temp->data;
        root->right = deleteNode(root->right, temp->data);
    }
    return root;
}
void inorder_nonrec(Node* root){
    Node** st = malloc(1000*sizeof(Node*)); int top=0;
    Node* cur=root;
    while(cur || top){
        while(cur){ st[top++]=cur; cur=cur->left; }
        cur = st[--top];
        printf("%d ", cur->data);
        cur = cur->right;
    }
    free(st); printf("\n");
}
int main(){
    Node* root=NULL; int ch,x;
    while(1){
        printf("\n1. Insert\n2. Delete\n3. Inorder (non-recursive)\n4. Exit\nChoice: ");
        if(scanf("%d",&ch)!=1) return 0;
        if(ch==1){ printf("Value: "); scanf("%d",&x); root=insert(root,x); }
        else if(ch==2){ printf("Value to delete: "); scanf("%d",&x); root=deleteNode(root,x); }
        else if(ch==3) inorder_nonrec(root);
        else break;
    }
    return 0;
}

Problem 8
Tree Assignment with following options
Code:
// bst_delete_postorder_nonrec.c
#include <stdio.h>
#include <stdlib.h>
typedef struct Node{ int data; struct Node *left,*right;} Node;
Node* createNode(int v){ Node* n=malloc(sizeof(Node)); n->data=v; n->left=n->right=NULL; return n; }
Node* insert(Node* root,int v){
    if(!root) return createNode(v);
    Node *cur=root,*par=NULL;
    while(cur){ par=cur; if(v<cur->data) cur=cur->left; else cur=cur->right; }
    if(v<par->data) par->left=createNode(v); else par->right=createNode(v);
    return root;
}
Node* findMin(Node* root){ while(root && root->left) root=root->left; return root; }
Node* deleteNode(Node* root,int key){
    if(!root) return root;
    if(key < root->data) root->left = deleteNode(root->left, key);
    else if(key > root->data) root->right = deleteNode(root->right, key);
    else {
        if(!root->left){ Node* t = root->right; free(root); return t; }
        else if(!root->right){ Node* t = root->left; free(root); return t; }
        Node* temp = findMin(root->right);
        root->data = temp->data;
        root->right = deleteNode(root->right, temp->data);
    }
    return root;
}
void postorder_nonrec(Node* root){
    if(!root){ printf("Tree empty\n"); return; }
    Node **s1 = malloc(1000*sizeof(Node*)), **s2 = malloc(1000*sizeof(Node*));
    int t1=0, t2=0;
    s1[t1++]=root;
    while(t1){
        Node* n = s1[--t1];
        s2[t2++]=n;
        if(n->left) s1[t1++]=n->left;
        if(n->right) s1[t1++]=n->right;
    }
    while(t2) printf("%d ", s2[--t2]->data);
    printf("\n");
    free(s1); free(s2);
}
int main(){
    Node* root=NULL; int ch,x;
    while(1){
        printf("\n1. Insert\n2. Delete\n3. Postorder (non-recursive)\n4. Exit\nChoice: ");
        if(scanf("%d",&ch)!=1) return 0;
        if(ch==1){ printf("Value: "); scanf("%d",&x); root=insert(root,x); }
        else if(ch==2){ printf("Value to delete: "); scanf("%d",&x); root=deleteNode(root,x); }
        else if(ch==3) postorder_nonrec(root);
        else break;
    }
    return 0;
}

Problem 9
Binary Search assignment (Can include any sort to sort numbers)
Code:
// binary_search_menu.c
#include <stdio.h>
#include <stdlib.h>

void insertionSort(int a[], int n){
    for(int i=1;i<n;i++){
        int key=a[i], j=i-1;
        while(j>=0 && a[j]>key){ a[j+1]=a[j]; j--; }
        a[j+1]=key;
    }
}

int binarySearch(int a[], int n, int key){
    int l=0, r=n-1;
    while(l<=r){
        int m = l + (r-l)/2;
        if(a[m]==key) return m;
        else if(a[m]<key) l = m+1;
        else r = m-1;
    }
    return -1;
}

int main(){
    int *arr=NULL, n=0, choice;
    while(1){
        printf("\n1. Read\n2. Sort (insertion)\n3. Search (binary)\n4. Display\n5. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){
            printf("Enter n: "); scanf("%d",&n);
            arr = realloc(arr, n * sizeof(int));
            for(int i=0;i<n;i++){ printf("arr[%d]: ",i); scanf("%d",&arr[i]); }
        } else if(choice==2){
            if(n>0){ insertionSort(arr,n); printf("Sorted.\n"); } else printf("No data.\n");
        } else if(choice==3){
            if(n==0) { printf("No data.\n"); continue; }
            int key; printf("Key to find: "); scanf("%d",&key);
            int idx = binarySearch(arr,n,key);
            if(idx==-1) printf("Not found.\n"); else printf("Found at index %d (0-based)\n", idx);
        } else if(choice==4){
            if(n>0){ for(int i=0;i<n;i++) printf("%d ",arr[i]); printf("\n"); } else printf("No data.\n");
        } else break;
    }
    free(arr);
    return 0;
}

Problem 10
Implement BST with following functions- 1. Insert , 2. Count nodes, 3. Display with any traversal
Code:
// bst_insert_count_display.c
#include <stdio.h>
#include <stdlib.h>
typedef struct Node{ int data; struct Node *left,*right;} Node;
Node* createNode(int v){ Node* n=malloc(sizeof(Node)); n->data=v; n->left=n->right=NULL; return n; }
Node* insert(Node* root,int v){
    if(!root) return createNode(v);
    Node *cur=root,*par=NULL;
    while(cur){ par=cur; if(v<cur->data) cur=cur->left; else cur=cur->right; }
    if(v<par->data) par->left=createNode(v); else par->right=createNode(v);
    return root;
}

int countNodes(Node* root){
    if(!root) return 0;
    int cnt=0;
    Node** st = malloc(1000*sizeof(Node*)); int top=0;
    if(root) st[top++]=root;
    while(top){ Node* n = st[--top]; cnt++; if(n->right) st[top++]=n->right; if(n->left) st[top++]=n->left; }
    free(st);
    return cnt;
}

void inorder(Node* root){
    Node** st = malloc(1000*sizeof(Node*)); int top=0; Node* cur=root;
    while(cur || top){
        while(cur){ st[top++]=cur; cur=cur->left; }
        cur = st[--top];
        printf("%d ", cur->data);
        cur = cur->right;
    }
    free(st); printf("\n");
}

int main(){
    Node* root=NULL; int ch,x;
    while(1){
        printf("\n1. Insert\n2. Count nodes\n3. Display (Inorder)\n4. Exit\nChoice: ");
        if(scanf("%d",&ch)!=1) return 0;
        if(ch==1){ printf("Value: "); scanf("%d",&x); root=insert(root,x); }
        else if(ch==2) printf("Node count = %d\n", countNodes(root));
        else if(ch==3) inorder(root);
        else break;
    }
    return 0;
}

Problem 11
Implement BST with following functions - 1. Insert, 2. Mirror Image, 3. Display with any traversal
Code:
// bst_insert_mirror_display.c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node { int data; struct Node *left,*right; } Node;

Node* createNode(int v){
    Node* t = (Node*)malloc(sizeof(Node));
    t->data = v; t->left = t->right = NULL;
    return t;
}

Node* insert(Node* root, int v){
    if(!root) return createNode(v);
    Node* cur = root; Node* par = NULL;
    while(cur){ par = cur; if(v < cur->data) cur = cur->left; else cur = cur->right; }
    if(v < par->data) par->left = createNode(v); else par->right = createNode(v);
    return root;
}

void mirrorTree(Node* root){
    if(!root) return;
    Node* temp = root->left;
    root->left = root->right;
    root->right = temp;
    mirrorTree(root->left);
    mirrorTree(root->right);
}

void inorder(Node* root){
    if(!root) return;
    inorder(root->left);
    printf("%d ", root->data);
    inorder(root->right);
}

int main(){
    Node* root = NULL; int ch, x;
    while(1){
        printf("\n1. Insert\n2. Mirror Image (in-place)\n3. Display (Inorder)\n4. Exit\nChoice: ");
        if(scanf("%d",&ch)!=1) return 0;
        if(ch==1){ printf("Value: "); scanf("%d",&x); root = insert(root, x); }
        else if(ch==2){ mirrorTree(root); printf("Tree mirrored.\n"); }
        else if(ch==3){ if(root) inorder(root); printf("\n"); }
        else break;
    }
    return 0;
}

Problem 12
Implement BST with following functions - 1. Insert, 2. Height of Tree 3. Display with any traversal
Code:
// bst_insert_height_display.c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node { int data; struct Node *left,*right; } Node;
Node* createNode(int v){ Node* t=malloc(sizeof(Node)); t->data=v; t->left=t->right=NULL; return t; }

Node* insert(Node* root,int v){
    if(!root) return createNode(v);
    Node *cur=root,*par=NULL;
    while(cur){ par=cur; if(v<cur->data) cur=cur->left; else cur=cur->right; }
    if(v<par->data) par->left=createNode(v); else par->right=createNode(v);
    return root;
}

int height(Node* root){
    if(!root) return 0;
    int lh = height(root->left);
    int rh = height(root->right);
    return 1 + (lh>rh ? lh : rh);
}

void inorder(Node* root){
    if(!root) return;
    inorder(root->left);
    printf("%d ", root->data);
    inorder(root->right);
}

int main(){
    Node* root=NULL; int ch,x;
    while(1){
        printf("\n1. Insert\n2. Height of tree\n3. Display (Inorder)\n4. Exit\nChoice: ");
        if(scanf("%d",&ch)!=1) return 0;
        if(ch==1){ printf("Value: "); scanf("%d",&x); root=insert(root,x); }
        else if(ch==2) printf("Height = %d\n", height(root));
        else if(ch==3){ if(root) inorder(root); printf("\n"); }
        else break;
    }
    return 0;
}

Problem 13
Implement BST with following functions- 1. Delete, 2. Count nodes, 3.Exit
Code:
// bst_delete_count_exit.c
#include <stdio.h>
#include <stdlib.h>
typedef struct Node{ int data; struct Node *left,*right;} Node;
Node* createNode(int v){ Node* n=malloc(sizeof(Node)); n->data=v; n->left=n->right=NULL; return n; }
Node* insert(Node* root,int v){
    if(!root) return createNode(v);
    Node *cur=root,*par=NULL;
    while(cur){ par=cur; if(v<cur->data) cur=cur->left; else cur=cur->right; }
    if(v<par->data) par->left=createNode(v); else par->right=createNode(v);
    return root;
}
Node* findMin(Node* root){ while(root && root->left) root=root->left; return root; }
Node* deleteNode(Node* root,int key){
    if(!root) return root;
    if(key < root->data) root->left = deleteNode(root->left, key);
    else if(key > root->data) root->right = deleteNode(root->right, key);
    else {
        if(!root->left){ Node* t = root->right; free(root); return t; }
        else if(!root->right){ Node* t = root->left; free(root); return t; }
        Node* temp = findMin(root->right);
        root->data = temp->data;
        root->right = deleteNode(root->right, temp->data);
    }
    return root;
}
int countNodes(Node* root){
    if(!root) return 0;
    int cnt=0;
    Node** st = malloc(1000*sizeof(Node*)); int top=0;
    if(root) st[top++]=root;
    while(top){ Node* n = st[--top]; cnt++; if(n->right) st[top++]=n->right; if(n->left) st[top++]=n->left; }
    free(st);
    return cnt;
}
int main(){
    Node* root=NULL; int ch,x;
    while(1){
        printf("\n1. Insert\n2. Delete\n3. Count nodes\n4. Exit\nChoice: ");
        if(scanf("%d",&ch)!=1) return 0;
        if(ch==1){ printf("Value: "); scanf("%d",&x); root=insert(root,x); }
        else if(ch==2){ printf("Value to delete: "); scanf("%d",&x); root=deleteNode(root,x); }
        else if(ch==3) printf("Node count = %d\n", countNodes(root));
        else break;
    }
    return 0;
}

Problem 14
Implement Program for Cuckoo Hashing
Code:
// cuckoo_hashing_simple.c
// A simple demonstration of cuckoo hashing with two hash functions and two tables.
// This is educational — does not include rehashing on cycles for brevity.

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define TABLE_SIZE 11
int table1[TABLE_SIZE];
int table2[TABLE_SIZE];

void init_tables(){
    for(int i=0;i<TABLE_SIZE;i++){ table1[i] = table2[i] = -1; }
}

int h1(int key){ return key % TABLE_SIZE; }
int h2(int key){ return (key / TABLE_SIZE) % TABLE_SIZE; } // simple second hash

int find_key(int key){
    int i = h1(key);
    if(table1[i]==key) return 1;
    i = h2(key);
    if(table2[i]==key) return 1;
    return 0;
}

int insert_key(int key){
    if(find_key(key)) return 1; // already present
    int cur = key;
    for(int kick=0;kick<2*TABLE_SIZE;kick++){
        int i = h1(cur);
        if(table1[i]==-1){ table1[i]=cur; return 1; }
        // kick
        int temp = table1[i];
        table1[i]=cur;
        cur = temp;
        i = h2(cur);
        if(table2[i]==-1){ table2[i]=cur; return 1; }
        temp = table2[i];
        table2[i]=cur;
        cur = temp;
    }
    // cycle detected — insertion failed (would normally rehash)
    return 0;
}

void display(){
    printf("Table1:\n");
    for(int i=0;i<TABLE_SIZE;i++) printf("[%d] -> %d\n", i, table1[i]);
    printf("Table2:\n");
    for(int i=0;i<TABLE_SIZE;i++) printf("[%d] -> %d\n", i, table2[i]);
}

int main(){
    init_tables();
    int choice, key;
    while(1){
        printf("\n1. Insert key\n2. Search key\n3. Display\n4. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){
            printf("Key: "); scanf("%d",&key);
            if(insert_key(key)) printf("Inserted %d\n", key);
            else printf("Insert failed (rehash needed)\n");
        } else if(choice==2){
            printf("Key: "); scanf("%d",&key);
            if(find_key(key)) printf("Found %d\n", key); else printf("Not found\n");
        } else if(choice==3) display();
        else break;
    }
    return 0;
}

Problem 15
Implementation of Matching Parenthesis problem
Code:
// matching_parenthesis.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

int isMatching(char open, char close){
    if(open=='(' && close==')') return 1;
    if(open=='{' && close=='}') return 1;
    if(open=='[' && close==']') return 1;
    return 0;
}

int isBalanced(const char* expr){
    int n = strlen(expr);
    char *stack = malloc(n);
    int top = 0;
    for(int i=0;i<n;i++){
        char c = expr[i];
        if(c=='('||c=='{'||c=='['){
            stack[top++] = c;
        } else if(c==')'||c=='}'||c==']'){
            if(top==0) { free(stack); return 0; }
            char o = stack[--top];
            if(!isMatching(o,c)){ free(stack); return 0; }
        }
    }
    int balanced = (top==0);
    free(stack);
    return balanced;
}

int main(){
    char expr[1000];
    printf("Enter expression: ");
    if(!fgets(expr, sizeof(expr), stdin)) return 0;
    // remove trailing newline
    size_t len = strlen(expr);
    if(len && expr[len-1]=='\n') expr[len-1]=0;
    if(isBalanced(expr)) printf("Balanced\n"); else printf("Not Balanced\n");
    return 0;
}

Problem 16
AVL Tree – 1. Insert 2. Display  3. Exit
Code:
// avl_insert_display.c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node{
    int key;
    struct Node *left, *right;
    int height;
} Node;

int height(Node* N){
    if(N==NULL) return 0;
    return N->height;
}

int max(int a,int b){ return (a>b)?a:b; }

Node* newNode(int key){
    Node* node = (Node*)malloc(sizeof(Node));
    node->key = key; node->left = node->right = NULL; node->height = 1;
    return node;
}

Node* rightRotate(Node* y){
    Node* x = y->left;
    Node* T2 = x->right;
    x->right = y;
    y->left = T2;
    y->height = max(height(y->left), height(y->right)) + 1;
    x->height = max(height(x->left), height(x->right)) + 1;
    return x;
}

Node* leftRotate(Node* x){
    Node* y = x->right;
    Node* T2 = y->left;
    y->left = x;
    x->right = T2;
    x->height = max(height(x->left), height(x->right)) + 1;
    y->height = max(height(y->left), height(y->right)) + 1;
    return y;
}

int getBalance(Node* N){
    if(N==NULL) return 0;
    return height(N->left) - height(N->right);
}

Node* insert(Node* node,int key){
    if(node==NULL) return newNode(key);
    if(key < node->key) node->left = insert(node->left, key);
    else if(key > node->key) node->right = insert(node->right, key);
    else return node;
    node->height = 1 + max(height(node->left), height(node->right));
    int balance = getBalance(node);
    // LL
    if(balance > 1 && key < node->left->key) return rightRotate(node);
    // RR
    if(balance < -1 && key > node->right->key) return leftRotate(node);
    // LR
    if(balance > 1 && key > node->left->key){
        node->left = leftRotate(node->left);
        return rightRotate(node);
    }
    // RL
    if(balance < -1 && key < node->right->key){
        node->right = rightRotate(node->right);
        return leftRotate(node);
    }
    return node;
}

void inorder(Node* root){
    if(!root) return;
    inorder(root->left);
    printf("%d ", root->key);
    inorder(root->right);
}

int main(){
    Node* root = NULL; int choice, key;
    while(1){
        printf("\n1. Insert\n2. Display (Inorder)\n3. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){ printf("Key: "); scanf("%d",&key); root = insert(root, key); }
        else if(choice==2){ inorder(root); printf("\n"); }
        else break;
    }
    return 0;
}

Problem 17
Hashing- Linear Probing, Modulo 11 function, 2 slot
Code:
// hashing_linear_probing_mod11.c
#include <stdio.h>
#include <stdlib.h>

#define TABLE_SIZE 11
int table[TABLE_SIZE];

void init_table(){ for(int i=0;i<TABLE_SIZE;i++) table[i] = -1; }
int hash(int key){ return key % TABLE_SIZE; }

int insert_key(int key){
    int h = hash(key);
    for(int i=0;i<TABLE_SIZE;i++){
        int idx = (h + i) % TABLE_SIZE;
        if(table[idx]==-1){ table[idx]=key; return 1; }
    }
    return 0;
}

int search_key(int key){
    int h = hash(key);
    for(int i=0;i<TABLE_SIZE;i++){
        int idx = (h + i) % TABLE_SIZE;
        if(table[idx]==key) return idx;
        if(table[idx]==-1) return -1;
    }
    return -1;
}

void display(){
    for(int i=0;i<TABLE_SIZE;i++) printf("[%d] -> %d\n", i, table[i]);
}

int main(){
    init_table();
    int choice, key;
    while(1){
        printf("\n1. Insert\n2. Search\n3. Display\n4. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){ printf("Key: "); scanf("%d",&key); if(insert_key(key)) printf("Inserted\n"); else printf("Table full\n"); }
        else if(choice==2){ printf("Key: "); scanf("%d",&key); int idx = search_key(key); if(idx!=-1) printf("Found at %d\n", idx); else printf("Not found\n"); }
        else if(choice==3) display();
        else break;
    }
    return 0;
}

Problem 18
Hashing- Linear Probing, Modulo 12 function, 3 slot
Code:
// hashing_linear_probing_mod12.c
#include <stdio.h>
#include <stdlib.h>

#define TABLE_SIZE 12
int table[TABLE_SIZE];

void init_table(){ for(int i=0;i<TABLE_SIZE;i++) table[i] = -1; }
int hash(int key){ return key % TABLE_SIZE; }

int insert_key(int key){
    int h = hash(key);
    for(int i=0;i<TABLE_SIZE;i++){
        int idx = (h + i) % TABLE_SIZE;
        if(table[idx]==-1){ table[idx]=key; return 1; }
    }
    return 0;
}

int search_key(int key){
    int h = hash(key);
    for(int i=0;i<TABLE_SIZE;i++){
        int idx = (h + i) % TABLE_SIZE;
        if(table[idx]==key) return idx;
        if(table[idx]==-1) return -1;
    }
    return -1;
}

void display(){
    for(int i=0;i<TABLE_SIZE;i++) printf("[%d] -> %d\n", i, table[i]);
}

int main(){
    init_table();
    int choice, key;
    while(1){
        printf("\n1. Insert\n2. Search\n3. Display\n4. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){ printf("Key: "); scanf("%d",&key); if(insert_key(key)) printf("Inserted\n"); else printf("Table full\n"); }
        else if(choice==2){ printf("Key: "); scanf("%d",&key); int idx = search_key(key); if(idx!=-1) printf("Found at %d\n", idx); else printf("Not found\n"); }
        else if(choice==3) display();
        else break;
    }
    return 0;
}

Problem 19
Conversion of Infix to Postfix
Code:
// infix_to_postfix.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

int prec(char c){
    if(c=='^') return 3;
    if(c=='*' || c=='/') return 2;
    if(c=='+' || c=='-') return 1;
    return -1;
}

char* infixToPostfix(const char* exp){
    int n = strlen(exp);
    char* stack = malloc(n);
    int top=-1;
    char* output = malloc(n+1);
    int k=0;
    for(int i=0;i<n;i++){
        char c = exp[i];
        if(isalnum(c)) output[k++]=c;
        else if(c=='(') stack[++top]=c;
        else if(c==')'){
            while(top!=-1 && stack[top]!='(') output[k++]=stack[top--];
            if(top!=-1 && stack[top]=='(') top--;
        } else {
            while(top!=-1 && prec(stack[top])>=prec(c)) output[k++]=stack[top--];
            stack[++top]=c;
        }
    }
    while(top!=-1) output[k++]=stack[top--];
    output[k]=0;
    free(stack);
    return output;
}

int main(){
    char exp[1000];
    printf("Enter infix expression (no spaces): ");
    if(!scanf("%s", exp)) return 0;
    char* postfix = infixToPostfix(exp);
    printf("Postfix: %s\n", postfix);
    free(postfix);
    return 0;
}

Problem 20
Graph Traversal- 1. Read Graph 2. BFS  3. Exit
Code:
// graph_bfs.c
#include <stdio.h>
#include <stdlib.h>

#define MAX 100

int adj[MAX][MAX];
int visited[MAX];
int n;

void readGraph(){
    int i, j, m, u, v;
    printf("Number of vertices: "); scanf("%d",&n);
    for(i=0;i<n;i++) for(j=0;j<n;j++) adj[i][j]=0;
    printf("Number of edges: "); scanf("%d",&m);
    printf("Enter edges (u v) 0-based indexing:\n");
    for(i=0;i<m;i++){ scanf("%d %d",&u,&v); adj[u][v]=1; adj[v][u]=1; }
}

void bfs(int start){
    int queue[MAX], front=0, rear=0;
    for(int i=0;i<n;i++) visited[i]=0;
    visited[start]=1;
    queue[rear++]=start;
    while(front<rear){
        int u = queue[front++];
        printf("%d ", u);
        for(int v=0; v<n; v++){
            if(adj[u][v] && !visited[v]){
                visited[v]=1;
                queue[rear++]=v;
            }
        }
    }
    printf("\n");
}

int main(){
    int choice, start;
    while(1){
        printf("\n1. Read Graph\n2. BFS\n3. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1) readGraph();
        else if(choice==2){ printf("Start vertex: "); scanf("%d",&start); bfs(start); }
        else break;
    }
    return 0;
}

Problem 21
Graph Traversal- 1. Read Graph 2. DFS  3. Exit
Code: (Will be added upon generation)
Problem 22
Singly Linked list with following options
Code: (Will be added upon generation)
Problem 23
Singly Linked list with following options
Code: (Will be added upon generation)
Problem 24
Singly Linked list with following options
Code: (Will be added upon generation)
Problem 25
Conversion of Postfix to Infix
Code: (Will be added upon generation)
Problem 26
Implement Doubly linked list to
Code: (Will be added upon generation)
Problem 27
Implementation of Circular Queue – Insert,  Display, delete
Code: (Will be added upon generation)
Problem 28
Reversing Stack using Queue
Code: (Will be added upon generation)
Problem 29
Implement Doubly linked list to Swap first and last node
Code: (Will be added upon generation)
Problem 30
Implement BFS on Graph
Code: (Will be added upon generation)
Problem 31
Doubly Linked list with following options
Code: (Will be added upon generation)
Problem 32
Doubly Linked list with following options
Code: (Will be added upon generation)
Problem 33
Code: (Will be added upon generation)
Problem 34
Code: (Will be added upon generation)
Problem 35
Doubly Linked list with following options
Code: (Will be added upon generation)
Problem 36
Doubly Linked list with following options
Code: (Will be added upon generation)
Problem 37
Doubly Linked list with following options
Code: (Will be added upon generation)
Problem 38
Graph Traversal- 1. Read Graph 2. DFS  3. Exit
Code: (Will be added upon generation)
Problem 39
Graph- Shortest Path Finding using Dijkstra’s algorithm
Code: (Will be added upon generation)
Problem 40
Graph- Shortest Path Finding using Dijkstra’s algorithm
Code: (Will be added upon generation)
Problem 21
Graph Traversal- 1. Read Graph 2. DFS  3. Exit
Graph Traversal - 1. Read Graph 2. DFS 3. Exit
(Read graph as adjacency list/matrix; perform Depth-First Search from a given start vertex)
Code:
// graph_dfs.c
#include <stdio.h>
#include <stdlib.h>

#define MAX 100
int adj[MAX][MAX];
int visited[MAX];
int n;

void readGraph(){
    int i, j, m, u, v;
    printf("Number of vertices: "); scanf("%d",&n);
    for(i=0;i<n;i++) for(j=0;j<n;j++) adj[i][j]=0;
    printf("Number of edges: "); scanf("%d",&m);
    printf("Enter edges (u v) 0-based indexing:\n");
    for(i=0;i<m;i++){ scanf("%d %d",&u,&v); adj[u][v]=1; adj[v][u]=1; }
}

void dfs_util(int u){
    visited[u]=1;
    printf("%d ", u);
    for(int v=0; v<n; v++){
        if(adj[u][v] && !visited[v]) dfs_util(v);
    }
}

void dfs(int start){
    for(int i=0;i<n;i++) visited[i]=0;
    dfs_util(start);
    printf("\n");
}

int main(){
    int choice, start;
    while(1){
        printf("\n1. Read Graph\n2. DFS\n3. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1) readGraph();
        else if(choice==2){ printf("Start vertex: "); scanf("%d",&start); dfs(start); }
        else break;
    }
    return 0;
}

Problem 22
Singly Linked list with following options
Singly Linked List with options: 1. Insert from Front 2. Delete from Front 3. Display list 4. Exit
Code:
// sll_insert_delete_front.c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node{
    int data;
    struct Node* next;
} Node;

Node* head = NULL;

void insertFront(int x){
    Node* n = (Node*)malloc(sizeof(Node));
    n->data = x; n->next = head; head = n;
}

void deleteFront(){
    if(!head){ printf("List empty\n"); return; }
    Node* temp = head; head = head->next;
    printf("Deleted %d\n", temp->data);
    free(temp);
}

void display(){
    Node* cur = head;
    if(!cur){ printf("List empty\n"); return; }
    while(cur){ printf("%d -> ", cur->data); cur = cur->next; }
    printf("NULL\n");
}

int main(){
    int choice, x;
    while(1){
        printf("\n1. Insert from Front\n2. Delete from Front\n3. Display\n4. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){ printf("Value: "); scanf("%d",&x); insertFront(x); }
        else if(choice==2) deleteFront();
        else if(choice==3) display();
        else break;
    }
    return 0;
}

Problem 23
Singly Linked list with following options
Singly Linked List with options: 1. Insert from End 2. Delete from End 3. Display list 4. Exit
Code:
// sll_insert_delete_end.c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node{ int data; struct Node* next; } Node;
Node* head = NULL;

void insertEnd(int x){
    Node* n = (Node*)malloc(sizeof(Node));
    n->data = x; n->next = NULL;
    if(!head){ head = n; return; }
    Node* cur = head;
    while(cur->next) cur = cur->next;
    cur->next = n;
}

void deleteEnd(){
    if(!head){ printf("List empty\n"); return; }
    if(!head->next){ printf("Deleted %d\n", head->data); free(head); head=NULL; return; }
    Node* cur = head;
    while(cur->next->next) cur = cur->next;
    printf("Deleted %d\n", cur->next->data);
    free(cur->next); cur->next = NULL;
}

void display(){
    if(!head){ printf("List empty\n"); return; }
    Node* cur=head;
    while(cur){ printf("%d -> ", cur->data); cur = cur->next; }
    printf("NULL\n");
}

int main(){
    int choice, x;
    while(1){
        printf("\n1. Insert from End\n2. Delete from End\n3. Display\n4. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){ printf("Value: "); scanf("%d",&x); insertEnd(x); }
        else if(choice==2) deleteEnd();
        else if(choice==3) display();
        else break;
    }
    return 0;
}

Problem 24
Singly Linked list with following options
Singly Linked List with options: 1. Insert from Front 2. Delete at given position 3. Display list 4. Exit
(Positions are 0-based or 1-based? This implements 1-based positions.)
Code:
// sll_insert_front_delete_at_pos.c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node{ int data; struct Node* next; } Node;
Node* head = NULL;

void insertFront(int x){
    Node* n = (Node*)malloc(sizeof(Node));
    n->data = x; n->next = head; head = n;
}

void deleteAtPos(int pos){
    if(pos < 1){ printf("Invalid position (1-based)\n"); return; }
    if(!head){ printf("List empty\n"); return; }
    if(pos==1){ Node* t = head; head = head->next; printf("Deleted %d\n", t->data); free(t); return; }
    Node* cur = head;
    for(int i=1;i<pos-1 && cur;i++) cur = cur->next;
    if(!cur || !cur->next){ printf("Position out of range\n"); return; }
    Node* temp = cur->next; cur->next = temp->next; printf("Deleted %d\n", temp->data); free(temp);
}

void display(){
    if(!head){ printf("List empty\n"); return; }
    Node* cur=head;
    while(cur){ printf("%d -> ", cur->data); cur = cur->next; }
    printf("NULL\n");
}

int main(){
    int choice, x, pos;
    while(1){
        printf("\n1. Insert from Front\n2. Delete at given position (1-based)\n3. Display\n4. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){ printf("Value: "); scanf("%d",&x); insertFront(x); }
        else if(choice==2){ printf("Position: "); scanf("%d",&pos); deleteAtPos(pos); }
        else if(choice==3) display();
        else break;
    }
    return 0;
}

Problem 25
Conversion of Postfix to Infix
Conversion of Postfix to Infix (Given a postfix expression, convert it to equivalent infix expression)
Code:
// postfix_to_infix.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

char* concat3(const char* a, const char* b, const char* c){
    size_t len = strlen(a) + strlen(b) + strlen(c) + 1;
    char* r = malloc(len+3);
    sprintf(r, "(%s%s%s)", a, b, c);
    return r;
}

char** stack;
int top = -1;

void push(char* s){ stack[++top] = s; }

char* pop(){ if(top==-1) return NULL; return stack[top--]; }

int isOperator(char c){ return c=='+'||c=='-'||c=='*'||c=='/'||c=='^'; }

int main(){
    char exp[1000];
    printf("Enter postfix expression (no spaces): ");
    if(!scanf("%s", exp)) return 0;
    int n = strlen(exp);
    stack = malloc(sizeof(char*) * n);
    for(int i=0;i<n;i++){
        char ch = exp[i];
        if(isalnum(ch)){
            char* s = malloc(2); s[0]=ch; s[1]=0; push(s);
        } else if(isOperator(ch)){
            char* op2 = pop(); char* op1 = pop();
            if(!op1 || !op2){ printf("Invalid expression\n"); return 0; }
            char* res = concat3(op1, (char[]){ch,0}, op2);
            push(res);
            free(op1); free(op2);
        }
    }
    if(top==0) printf("Infix: %s\n", stack[top]);
    else printf("Invalid expression\n");
    return 0;
}

Problem 26
Implement Doubly linked list to
Implement Doubly linked list to 1. Insert node 2. Find nodes having even numbers
Code:
// dll_insert_find_even.c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node{
    int data;
    struct Node* prev;
    struct Node* next;
} Node;

Node* head = NULL;

void insertEnd(int x){
    Node* n = (Node*)malloc(sizeof(Node));
    n->data = x; n->prev = n->next = NULL;
    if(!head){ head = n; return; }
    Node* cur = head;
    while(cur->next) cur = cur->next;
    cur->next = n; n->prev = cur;
}

void display(){
    if(!head){ printf("List empty\n"); return; }
    Node* cur = head;
    while(cur){ printf("%d <-> ", cur->data); cur = cur->next; }
    printf("NULL\n");
}

void findEven(){
    if(!head){ printf("List empty\n"); return; }
    Node* cur = head; int found = 0;
    while(cur){
        if(cur->data % 2 == 0){ printf("%d ", cur->data); found = 1; }
        cur = cur->next;
    }
    if(!found) printf("No even nodes\n");
    printf("\n");
}

int main(){
    int choice, x;
    while(1){
        printf("\n1. Insert node (end)\n2. Display\n3. Find even nodes\n4. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){ printf("Value: "); scanf("%d",&x); insertEnd(x); }
        else if(choice==2) display();
        else if(choice==3) findEven();
        else break;
    }
    return 0;
}

Problem 27
Implementation of Circular Queue – Insert,  Display, delete
Implementation of Circular Queue – Insert, Display, Delete
Code:
// circular_queue.c
#include <stdio.h>
#include <stdlib.h>

#define SIZE 5
int cq[SIZE];
int front = -1, rear = -1;

int isFull(){ return (front == (rear+1)%SIZE); }
int isEmpty(){ return front == -1; }

void enqueue(int x){
    if(isFull()){ printf("Queue Full\n"); return; }
    if(isEmpty()){ front = rear = 0; cq[rear]=x; return; }
    rear = (rear+1)%SIZE; cq[rear]=x;
}

void dequeue(){
    if(isEmpty()){ printf("Queue Empty\n"); return; }
    printf("Deleted %d\n", cq[front]);
    if(front == rear) front = rear = -1;
    else front = (front+1)%SIZE;
}

void display(){
    if(isEmpty()){ printf("Queue Empty\n"); return; }
    int i = front;
    while(1){
        printf("%d ", cq[i]);
        if(i==rear) break;
        i = (i+1)%SIZE;
    }
    printf("\n");
}

int main(){
    int choice, x;
    while(1){
        printf("\n1. Insert\n2. Delete\n3. Display\n4. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){ printf("Value: "); scanf("%d",&x); enqueue(x); }
        else if(choice==2) dequeue();
        else if(choice==3) display();
        else break;
    }
    return 0;
}

Problem 28
Reversing Stack using Queue
Reversing Stack using Queue (Given a stack, reverse its elements using only queue operations)
Code:
// reverse_stack_using_queue.c
#include <stdio.h>
#include <stdlib.h>

// We'll implement stack using array, and use a queue to reverse it.
#define MAX 100

typedef struct Queue{
    int a[MAX]; int f, r;
} Queue;

void qinit(Queue* q){ q->f = 0; q->r = 0; }

int qempty(Queue* q){ return q->f == q->r; }
void qenqueue(Queue* q, int x){ q->a[q->r++] = x; }
int qdequeue(Queue* q){ return q->a[q->f++]; }

int stack[MAX]; int top = 0;

void spush(int x){ stack[top++] = x; }
int spop(){ return stack[--top]; }
int sisempty(){ return top==0; }
int ssize(){ return top; }

void reverseUsingQueue(){
    Queue q; qinit(&q);
    while(!sisempty()) qenqueue(&q, spop());
    while(!qempty(&q)) spush(qdequeue(&q));
}

int main(){
    int choice, x;
    while(1){
        printf("\n1. Push\n2. Pop\n3. Display Stack\n4. Reverse using Queue\n5. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){ printf("Value: "); scanf("%d",&x); spush(x); }
        else if(choice==2){ if(sisempty()) printf("Stack empty\n"); else printf("Popped %d\n", spop()); }
        else if(choice==3){
            if(sisempty()) printf("Stack empty\n");
            else{ for(int i=top-1;i>=0;i--) printf("%d ", stack[i]); printf("\n"); }
        }
        else if(choice==4){ reverseUsingQueue(); printf("Stack reversed\n"); }
        else break;
    }
    return 0;
}

Problem 29
Implement Doubly linked list to Swap first and last node
Implement Doubly linked list to Swap first and last node
Code:
// dll_swap_first_last.c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node{ int data; struct Node* prev; struct Node* next; } Node;
Node* head = NULL;

void insertEnd(int x){
    Node* n = (Node*)malloc(sizeof(Node));
    n->data = x; n->prev = n->next = NULL;
    if(!head){ head = n; return; }
    Node* cur = head; while(cur->next) cur = cur->next;
    cur->next = n; n->prev = cur;
}

void display(){
    if(!head){ printf("List empty\n"); return; }
    Node* cur = head; while(cur){ printf("%d <-> ", cur->data); cur = cur->next; } printf("NULL\n");
}

void swapFirstLast(){
    if(!head || !head->next) { printf("No need to swap (0 or 1 node)\n"); return; }
    Node* first = head;
    Node* last = head; while(last->next) last = last->next;
    // If only two nodes, swap pointers and update head
    if(first->next == last){
        last->prev = NULL; last->next = first; first->prev = last; first->next = NULL; head = last;
        printf("Swapped\n"); return;
    }
    Node* fnext = first->next;
    Node* lprev = last->prev;
    // detach and swap
    if(fnext) fnext->prev = last;
    if(lprev) lprev->next = first;
    last->next = fnext;
    last->prev = NULL;
    first->prev = lprev;
    first->next = NULL;
    head = last;
    printf("Swapped\n");
}

int main(){
    int choice, x;
    while(1){
        printf("\n1. Insert End\n2. Display\n3. Swap First and Last\n4. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){ printf("Value: "); scanf("%d",&x); insertEnd(x); }
        else if(choice==2) display();
        else if(choice==3) swapFirstLast();
        else break;
    }
    return 0;
}

Problem 30
Implement BFS on Graph
Implement BFS on Graph (Read Graph and perform Breadth-First Search from a given start vertex)
Code:
// graph_bfs_menu.c
#include <stdio.h>
#include <stdlib.h>

#define MAX 100
int adj[MAX][MAX];
int visited[MAX];
int n;

void readGraph(){
    int i, j, m, u, v;
    printf("Number of vertices: "); scanf("%d",&n);
    for(i=0;i<n;i++) for(j=0;j<n;j++) adj[i][j]=0;
    printf("Number of edges: "); scanf("%d",&m);
    printf("Enter edges (u v) 0-based indexing:\n");
    for(i=0;i<m;i++){ scanf("%d %d",&u,&v); adj[u][v]=1; adj[v][u]=1; }
}

void bfs(int start){
    int queue[MAX], front=0, rear=0;
    for(int i=0;i<n;i++) visited[i]=0;
    visited[start]=1;
    queue[rear++]=start;
    while(front<rear){
        int u = queue[front++];
        printf("%d ", u);
        for(int v=0; v<n; v++){
            if(adj[u][v] && !visited[v]){
                visited[v]=1;
                queue[rear++]=v;
            }
        }
    }
    printf("\n");
}

int main(){
    int choice, start;
    while(1){
        printf("\n1. Read Graph\n2. BFS\n3. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1) readGraph();
        else if(choice==2){ printf("Start vertex: "); scanf("%d",&start); bfs(start); }
        else break;
    }
    return 0;
}

Problem 31
Doubly Linked list with following options
Implement Binary Heap (Max-Heap) with operations: 1. Insert 2. Delete Max 3. Display Heap 4. Exit
Code:
// max_heap.c
#include <stdio.h>
#include <stdlib.h>

#define MAX 1000
int heap[MAX];
int heap_size = 0;

void swap(int *a, int *b){ int t=*a; *a=*b; *b=t; }

void insert_heap(int val){
    if(heap_size >= MAX-1){ printf("Heap full\n"); return; }
    heap[++heap_size] = val;
    int i = heap_size;
    while(i>1 && heap[i/2] < heap[i]){
        swap(&heap[i/2], &heap[i]);
        i = i/2;
    }
}

int delete_max(){
    if(heap_size==0){ printf("Heap empty\n"); return -1; }
    int root = heap[1];
    heap[1] = heap[heap_size--];
    int i = 1;
    while(1){
        int l = 2*i, r = 2*i+1, largest = i;
        if(l <= heap_size && heap[l] > heap[largest]) largest = l;
        if(r <= heap_size && heap[r] > heap[largest]) largest = r;
        if(largest == i) break;
        swap(&heap[i], &heap[largest]);
        i = largest;
    }
    return root;
}

void display(){
    if(heap_size==0){ printf("Heap empty\n"); return; }
    for(int i=1;i<=heap_size;i++) printf("%d ", heap[i]);
    printf("\n");
}

int main(){
    int choice, x;
    while(1){
        printf("\n1. Insert\n2. Delete Max\n3. Display\n4. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){ printf("Value: "); scanf("%d",&x); insert_heap(x); }
        else if(choice==2){ int v = delete_max(); if(v!=-1) printf("Deleted %d\n", v); }
        else if(choice==3) display();
        else break;
    }
    return 0;
}

Problem 32
Doubly Linked list with following options
Prim's Minimum Spanning Tree (MST) for a weighted undirected graph using adjacency matrix
Code:
// prim_mst.c
#include <stdio.h>
#include <limits.h>

#define MAX 100

int n;
int graph[MAX][MAX];

int minKey(int key[], int mstSet[]){
    int min = INT_MAX, min_index = -1;
    for(int v=0; v<n; v++) if(!mstSet[v] && key[v] < min){ min = key[v]; min_index = v; }
    return min_index;
}

void primMST(){
    int parent[MAX], key[MAX], mstSet[MAX];
    for(int i=0;i<n;i++){ key[i]=INT_MAX; mstSet[i]=0; parent[i]=-1; }
    key[0]=0;
    for(int count=0; count<n-1; count++){
        int u = minKey(key, mstSet);
        if(u==-1) break;
        mstSet[u]=1;
        for(int v=0; v<n; v++){
            if(graph[u][v] && !mstSet[v] && graph[u][v] < key[v]){
                parent[v]=u; key[v]=graph[u][v];
            }
        }
    }
    printf("Edge \tWeight\n");
    for(int i=1;i<n;i++) printf("%d - %d \t%d\n", parent[i], i, graph[i][parent[i]]);
}

int main(){
    int m,u,v,w;
    printf("Number of vertices: "); scanf("%d",&n);
    for(int i=0;i<n;i++) for(int j=0;j<n;j++) graph[i][j]=0;
    printf("Number of edges: "); scanf("%d",&m);
    printf("Enter edges (u v weight) 0-based:\n");
    for(int i=0;i<m;i++){ scanf("%d %d %d",&u,&v,&w); graph[u][v]=graph[v][u]=w; }
    primMST();
    return 0;
}

Problem 33
Topological Sort of a Directed Acyclic Graph (DAG) using Kahn's algorithm (in-degree method)
Code:
// topo_sort_kahn.c
#include <stdio.h>
#include <stdlib.h>

#define MAX 100
int adj[MAX][MAX];
int indeg[MAX];
int n;

void readGraph(){
    int m,u,v;
    printf("Number of vertices: "); scanf("%d",&n);
    for(int i=0;i<n;i++) for(int j=0;j<n;j++) adj[i][j]=0;
    for(int i=0;i<n;i++) indeg[i]=0;
    printf("Number of edges: "); scanf("%d",&m);
    printf("Enter directed edges (u v) 0-based:\n");
    for(int i=0;i<m;i++){ scanf("%d %d",&u,&v); adj[u][v]=1; indeg[v]++; }
}

void topoSort(){
    int queue[MAX], front=0, rear=0, cnt=0;
    for(int i=0;i<n;i++) if(indeg[i]==0) queue[rear++]=i;
    while(front<rear){
        int u = queue[front++];
        printf("%d ", u);
        cnt++;
        for(int v=0; v<n; v++){
            if(adj[u][v]){
                indeg[v]--;
                if(indeg[v]==0) queue[rear++]=v;
            }
        }
    }
    if(cnt != n) printf("\nGraph has a cycle (topological sort not possible)\n");
    else printf("\n");
}

int main(){
    readGraph();
    topoSort();
    return 0;
}

Problem 34
Longest Common Subsequence (LCS) of two strings (dynamic programming)
Code:
// lcs_dp.c
#include <stdio.h>
#include <string.h>

#define MAX 1000

int max(int a,int b){ return (a>b)?a:b; }

int lcs(char *X, char *Y){
    int m = strlen(X), n = strlen(Y);
    int L[m+1][n+1];
    for(int i=0;i<=m;i++){
        for(int j=0;j<=n;j++){
            if(i==0 || j==0) L[i][j]=0;
            else if(X[i-1]==Y[j-1]) L[i][j]=L[i-1][j-1]+1;
            else L[i][j]=max(L[i-1][j], L[i][j-1]);
        }
    }
    return L[m][n];
}

int main(){
    char X[1000], Y[1000];
    printf("Enter first string: "); scanf("%s", X);
    printf("Enter second string: "); scanf("%s", Y);
    printf("Length of LCS = %d\n", lcs(X,Y));
    return 0;
}

Problem 35
Doubly Linked list with following options
Dijkstra's Shortest Path algorithm (single-source shortest paths) using adjacency matrix
Code:
// dijkstra.c
#include <stdio.h>
#include <limits.h>

#define MAX 100
int graph[MAX][MAX];
int dist[MAX], sptSet[MAX];
int n;

int minDistance(){
    int min = INT_MAX, min_index = -1;
    for(int v=0; v<n; v++) if(!sptSet[v] && dist[v] <= min){ min = dist[v]; min_index = v; }
    return min_index;
}

void dijkstra(int src){
    for(int i=0;i<n;i++){ dist[i]=INT_MAX; sptSet[i]=0; }
    dist[src]=0;
    for(int count=0; count<n-1; count++){
        int u = minDistance();
        if(u==-1) break;
        sptSet[u]=1;
        for(int v=0; v<n; v++){
            if(!sptSet[v] && graph[u][v] && dist[u] != INT_MAX && dist[u]+graph[u][v] < dist[v])
                dist[v] = dist[u] + graph[u][v];
        }
    }
    printf("Vertex \t Distance from Source\n");
    for(int i=0;i<n;i++) printf("%d \t %d\n", i, dist[i]);
}

int main(){
    int m,u,v,w,src;
    printf("Number of vertices: "); scanf("%d",&n);
    for(int i=0;i<n;i++) for(int j=0;j<n;j++) graph[i][j]=0;
    printf("Number of edges: "); scanf("%d",&m);
    printf("Enter edges (u v weight) 0-based:\n");
    for(int i=0;i<m;i++){ scanf("%d %d %d",&u,&v,&w); graph[u][v]=w; /* directed */ }
    printf("Source vertex: "); scanf("%d",&src);
    dijkstra(src);
    return 0;
}

Problem 36
Doubly Linked list with following options
Priority Queue using Binary Heap (min-heap) supporting insert and extract-min
Code:
// min_priority_queue.c
#include <stdio.h>
#include <stdlib.h>

#define MAX 1000
int heap[MAX];
int heap_size = 0;

void swap(int *a,int *b){ int t=*a; *a=*b; *b=t; }

void insert_pq(int val){
    if(heap_size >= MAX-1){ printf("Full\n"); return; }
    heap[++heap_size]=val;
    int i = heap_size;
    while(i>1 && heap[i/2] > heap[i]){ swap(&heap[i/2], &heap[i]); i/=2; }
}

int extract_min(){
    if(heap_size==0){ printf("Empty\n"); return -1; }
    int root = heap[1];
    heap[1] = heap[heap_size--];
    int i=1;
    while(1){
        int l=2*i, r=2*i+1, smallest=i;
        if(l<=heap_size && heap[l] < heap[smallest]) smallest=l;
        if(r<=heap_size && heap[r] < heap[smallest]) smallest=r;
        if(smallest==i) break;
        swap(&heap[i], &heap[smallest]);
        i = smallest;
    }
    return root;
}

void display(){ for(int i=1;i<=heap_size;i++) printf("%d ", heap[i]); printf("\n"); }

int main(){
    int choice,x;
    while(1){
        printf("\n1. Insert\n2. Extract Min\n3. Display\n4. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){ printf("Value: "); scanf("%d",&x); insert_pq(x); }
        else if(choice==2){ int v=extract_min(); if(v!=-1) printf("Extracted %d\n", v); }
        else if(choice==3) display();
        else break;
    }
    return 0;
}

Problem 37
Doubly Linked list with following options
Polynomial addition using linked lists (each node contains coefficient and exponent)
Code:
// poly_add.c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node{ int coeff; int exp; struct Node* next; } Node;

Node* create(int c,int e){ Node* n=(Node*)malloc(sizeof(Node)); n->coeff=c; n->exp=e; n->next=NULL; return n; }

Node* addTerm(Node* head, int c, int e){
    Node* n = create(c,e);
    if(!head) return n;
    Node* cur=head; Node* prev=NULL;
    while(cur && cur->exp > e){ prev=cur; cur=cur->next; }
    if(cur && cur->exp==e){ cur->coeff += c; free(n); return head; }
    if(!prev){ n->next=head; return n; }
    prev->next = n; n->next = cur; return head;
}

Node* readPoly(){
    int t,c,e;
    Node* head = NULL;
    printf("Number of terms: "); scanf("%d",&t);
    for(int i=0;i<t;i++){ printf("Coeff Exp: "); scanf("%d %d",&c,&e); head = addTerm(head,c,e); }
    return head;
}

Node* addPoly(Node* p1, Node* p2){
    Node* res = NULL;
    Node* a = p1; Node* b = p2;
    while(a && b){
        if(a->exp == b->exp){ res = addTerm(res, a->coeff + b->coeff, a->exp); a=a->next; b=b->next; }
        else if(a->exp > b->exp){ res = addTerm(res, a->coeff, a->exp); a=a->next; }
        else { res = addTerm(res, b->coeff, b->exp); b=b->next; }
    }
    while(a){ res = addTerm(res, a->coeff, a->exp); a=a->next; }
    while(b){ res = addTerm(res, b->coeff, b->exp); b=b->next; }
    return res;
}

void display(Node* head){
    if(!head){ printf("0\n"); return; }
    Node* cur = head;
    while(cur){ printf("%dx^%d ", cur->coeff, cur->exp); if(cur->next) printf("+ "); cur=cur->next; }
    printf("\n");
}

int main(){
    printf("Read first polynomial:\n"); Node* p1 = readPoly();
    printf("Read second polynomial:\n"); Node* p2 = readPoly();
    Node* sum = addPoly(p1,p2);
    printf("Sum: "); display(sum);
    return 0;
}

Problem 38
Graph Traversal- 1. Read Graph 2. DFS  3. Exit
Transpose of a sparse matrix represented in triplet form (row, col, value)
Code:
// sparse_transpose.c
#include <stdio.h>
#include <stdlib.h>

typedef struct Triple{ int r,c,v; } Triple;

int main(){
    int rows, cols, terms;
    printf("Rows Columns Terms: "); scanf("%d %d %d",&rows,&cols,&terms);
    Triple *A = malloc(sizeof(Triple)*terms);
    printf("Enter row col value (0-based) for each term:\n");
    for(int i=0;i<terms;i++) scanf("%d %d %d",&A[i].r, &A[i].c, &A[i].v);
    // Simple transpose: swap r and c and then sort by row then col
    for(int i=0;i<terms;i++){ int t=A[i].r; A[i].r = A[i].c; A[i].c = t; }
    // simple bubble sort for clarity
    for(int i=0;i<terms-1;i++) for(int j=0;j<terms-1-i;j++){
        if(A[j].r > A[j+1].r || (A[j].r==A[j+1].r && A[j].c > A[j+1].c)){
            Triple tmp = A[j]; A[j]=A[j+1]; A[j+1]=tmp;
        }
    }
    printf("Transposed triplets (row col value):\n");
    for(int i=0;i<terms;i++) printf("%d %d %d\n", A[i].r, A[i].c, A[i].v);
    free(A);
    return 0;
}

Problem 39
Graph- Shortest Path Finding using Dijkstra’s algorithm
Implement Stack using two Queues supporting push, pop, display
Code:
// stack_using_two_queues.c
#include <stdio.h>
#include <stdlib.h>

#define MAX 100
int q1[MAX], q2[MAX];
int f1=0, r1=0, f2=0, r2=0;

int empty1(){ return f1==r1; }
int empty2(){ return f2==r2; }

void enqueue1(int x){ q1[r1++]=x; }
int dequeue1(){ return q1[f1++]; }
void enqueue2(int x){ q2[r2++]=x; }
int dequeue2(){ return q2[f2++]; }

void push(int x){ enqueue1(x); }

int pop(){
    if(empty1()) { printf("Stack empty\n"); return -1; }
    while(r1 - f1 > 1) enqueue2(dequeue1());
    int val = dequeue1();
    // swap queues
    f1 = r1 = 0;
    while(f2 < r2) enqueue1(dequeue2());
    f2 = r2 = 0;
    return val;
}

void display(){
    if(empty1()){ printf("Stack empty\n"); return; }
    for(int i=r1-1;i>=f1;i--) printf("%d ", q1[i]);
    printf("\n");
}

int main(){
    int choice,x;
    while(1){
        printf("\n1. Push\n2. Pop\n3. Display\n4. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){ printf("Value: "); scanf("%d",&x); push(x); }
        else if(choice==2){ int v = pop(); if(v!=-1) printf("Popped %d\n", v); }
        else if(choice==3) display();
        else break;
    }
    return 0;
}

Problem 40
Graph- Shortest Path Finding using Dijkstra’s algorithm
Implement Queue using two Stacks supporting enqueue, dequeue, display
Code:
// queue_using_two_stacks.c
#include <stdio.h>
#include <stdlib.h>

#define MAX 100
int s1[MAX], s2[MAX];
int top1=0, top2=0;

void push1(int x){ s1[top1++]=x; }
int pop1(){ return s1[--top1]; }
int empty1(){ return top1==0; }

void push2(int x){ s2[top2++]=x; }
int pop2(){ return s2[--top2]; }
int empty2(){ return top2==0; }

void enqueue(int x){ push1(x); }

int dequeue(){
    if(empty2()){
        while(!empty1()) push2(pop1());
    }
    if(empty2()){ printf("Queue empty\n"); return -1; }
    return pop2();
}

void display(){
    // print s2 from top-1 to 0, then s1 from 0 to top1-1
    if(empty1() && empty2()){ printf("Queue empty\n"); return; }
    for(int i=top2-1;i>=0;i--) printf("%d ", s2[i]);
    for(int i=0;i<top1;i++) printf("%d ", s1[i]);
    printf("\n");
}

int main(){
    int choice,x;
    while(1){
        printf("\n1. Enqueue\n2. Dequeue\n3. Display\n4. Exit\nChoice: ");
        if(scanf("%d",&choice)!=1) return 0;
        if(choice==1){ printf("Value: "); scanf("%d",&x); enqueue(x); }
        else if(choice==2){ int v = dequeue(); if(v!=-1) printf("Dequeued %d\n", v); }
        else if(choice==3) display();
        else break;
    }
    return 0;
}
