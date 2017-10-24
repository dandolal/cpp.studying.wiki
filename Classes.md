    class Heap {

        int* buffer_;
        int size_;

      public:
        
        ~Heap() {
           . . .
        }
        
        Heap(int size, int* arr) : size_(size) {
           . . .
        }


        int getSize() const {
            return size_;
        }
    }
